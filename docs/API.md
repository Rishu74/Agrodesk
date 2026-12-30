# AgroDesk API & Integration Guide

This document is the single reference for how the AgroDesk frontend, backend,
worker, and third-party providers talk to each other. It covers the REST API,
authentication, the frontend API client, background jobs, webhooks, external
integrations, environment variables, and how to extend the API safely.

- Interactive Swagger UI: `http://localhost:3001/api/docs`
- Raw OpenAPI 3.0 spec: `http://localhost:3001/api/openapi.json` (source: `backend/openapi.json`)
- Backend entry point: `backend/src/index.ts`
- Frontend API client: `frontend/src/lib/api.ts`

---

## 1. Architecture at a glance

```
┌────────────────────┐         HTTPS / JSON          ┌─────────────────────────────┐
│  React 19 + Vite   │  Authorization: Bearer <JWT>  │  Express API (Railway)      │
│  frontend/         │ ────────────────────────────▶ │  backend/src/index.ts       │
│  lib/api.ts        │ ◀──────────────────────────── │  port 3001 (/api/*)         │
└────────────────────┘        JSON responses         └───────┬─────────────┬───────┘
                                                             │             │
                              ┌──────────────────────────────┘             │ enqueue
                              ▼                                            ▼
                    ┌───────────────────┐                      ┌──────────────────────┐
                    │ PostgreSQL        │                      │ Redis + BullMQ       │
                    │ (Prisma ORM)      │                      │ queue: agrodesk:     │
                    └───────────────────┘                      │       agent-jobs     │
                              ▲                              └──────────┬───────────┘
                              │                                         │ consume
                    ┌─────────┴─────────┐                    ┌──────────▼───────────┐
                    │ External providers│                    │ Agent Worker          │
                    │ Gemini, Sarvam,   │◀───────────────────│ backend/src/worker.ts │
                    │ Twilio, MSG91,    │  TTS/STT/LLM/send  │ (separate process)    │
                    │ Plivo/Exotel, S3  │                    └──────────┬───────────┘
                    └───────────────────┘                               │
                              ▲                                         │ outbound calls /
                              │ inbound webhooks (Twilio, Exotel,       │ messages
                              │ Plivo IVR, media WebSocket)             ▼
                              └────────────────────────────  farmers & staff phones
```

Two Node processes share the same codebase and database:

| Process | Entry point | Dev command | Production |
|---|---|---|---|
| API server | `backend/src/index.ts` | `npm run dev` (tsx watch) | Railway API service, `npm start` |
| Worker | `backend/src/worker.ts` | `npm run dev:worker` | Railway worker service, `npm run worker` (`railway.worker.toml`) |

The frontend is a static SPA deployed to Vercel; it calls the API directly over
HTTPS using `VITE_API_URL`.

---

## 2. Base URLs and environments

| Environment | Frontend URL | API base URL | How requests are routed |
|---|---|---|---|
| Local dev | `http://localhost:5173` | `http://localhost:3001` | `frontend/.env` sets `VITE_API_URL=http://localhost:3001`. Vite also proxies `/api` → `http://localhost:3001` (`frontend/vite.config.ts`). |
| Production | Vercel frontend | Railway backend, e.g. `https://<service>.up.railway.app` | Set `VITE_API_URL` to the Railway URL at build time (see `ops-deploy-runbook.md`). |

> **Note:** the comment at the top of `frontend/src/lib/api.ts` mentions Vercel
> rewriting `/api/*` to Railway, but the root `vercel.json` only contains the SPA
> fallback rewrite to `/index.html`. In practice production builds must set
> `VITE_API_URL`. A few pages (`UsedTractor.tsx`, `AIAccountant.tsx`) also fall
> back to `http://localhost:3001` when `VITE_API_URL` is unset — a missing build
> variable will therefore break those calls in production.

Local quick start:

```bash
# from repo root (AgroDesk/)
cp backend/.env.example backend/.env    # fill in keys
cd backend && npx prisma db push && npx prisma generate
cd .. && ./start.sh                     # starts API, worker, frontend
```

Health check: `GET http://localhost:3001/api/health` →
`{ "status": "ok", "service": "AgroDesk API", "version": "1.0.0", "db": "ok", "timestamp": "..." }`

---

## 3. Authentication & authorization

### 3.1 JWT flow

1. The dealer logs in via `POST /api/auth/login`, registers via
   `POST /api/auth/register`, or signs in with Google via `POST /api/auth/google`.
2. The API returns `{ token, dealer }`. The token is a JWT signed with
   `JWT_SECRET` and expires in **30 days**.
3. Token payload:

   ```json
   { "dealer_id": "<dealer id>", "phone": "<dealer phone>", "is_demo": false, "iat": 0, "exp": 0 }
   ```

4. Every protected request sends `Authorization: Bearer <token>`.
5. `authMiddleware` (`backend/src/middleware/auth.ts`) verifies the token and
   attaches `req.dealer_id` and `req.is_demo`. A missing/invalid token returns
   `401 { "error": "Authorization required" }` or `{ "error": "Invalid or expired token" }`.

```bash
# Login with the seeded demo account
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"phone":"+919999999999","password":"demo1234"}'

# Call a protected endpoint
curl http://localhost:3001/api/contacts \
  -H "Authorization: Bearer <token>"
```

### 3.2 Tenant isolation

- **The dealership is always taken from the verified JWT**, never trusted from
  `?dealer_id=` or a request body. Query params such as `dealer_id` sent by some
  frontend helpers are simply ignored by the backend.
- Single-record routes fetch the row, check `row.dealer_id === req.dealer_id`,
  and return `404 { "error": "Not found" }` on mismatch (they do not reveal that
  the record exists).
- List endpoints filter by `dealer_id` from the token.
- When adding endpoints, follow this pattern. See
  `backend/src/tests/tenant-isolation.test.ts`.

### 3.3 Auth endpoint details

| Method | Path | Body | Success | Notes |
|---|---|---|---|---|
| POST | `/api/auth/login` | `{ phone, password }` | `200 { token, dealer }` | `401` on bad credentials. Google-only accounts (empty `password_hash`) cannot password-login. Demo login resets demo data. |
| POST | `/api/auth/register` | `{ name, phone (≥10 chars), password (≥6), city?, district? }` | `201 { token, dealer }` | `409` if phone exists. |
| POST | `/api/auth/google` | `{ credential }` (Google ID token) | `200 { token, dealer }` | `503` if `GOOGLE_CLIENT_ID` is unset; `401` on invalid token. Creates a dealer on first sign-in. |
| GET | `/api/auth/me` | — | `200 { dealer }` | Verifies the bearer token inside the router itself. |
| PATCH | `/api/auth/profile` | `{ name?, city?, district?, gst_number?, phone?, email?, language? }` | `200 { dealer, success }` | `email` accepts a valid email or `""`. |

Auth routes are mounted with a stricter rate limiter (see §5.4).

### 3.4 Demo accounts (`demoGuard`)

A demo token (`is_demo: true`) can browse, create and edit records, but:

- **Real outbound actions are simulated** with `200 { success: true, demo: true, simulated: true, message }`:
  `POST /api/jobs`, `POST /api/recovery/bulk`, `POST /api/recovery/:id/contact`,
  `POST /api/documents/send-to-accountant`.
- **All `DELETE` requests under `/api/*` are blocked** with the same simulated-success shape.
- Demo data is wiped and re-seeded on every demo login (`resetDemoData`).

`demoGuard` is mounted on contacts, campaigns, recovery, tractors, dashboard,
documents, support, and the job-creation route. It is not mounted on
conversations, onboarding, AI, or the support-voice router.

---

## 4. Frontend API integration

### 4.1 Files

| File | Role |
|---|---|
| `frontend/src/lib/api.ts` | Single API client: base URL, token lookup, `req<T>()` fetch wrapper, typed namespaces (`authApi`, `api.contacts`, `api.campaigns`, …). |
| `frontend/src/lib/useApi.ts` | `useApi(fn, deps)` React hook returning `{ data, loading, error, refetch }`. Handles cancellation on unmount/dep change. |
| `frontend/src/store/index.ts` | Zustand store; auth state is persisted to `localStorage` under the key **`agrodesk-auth`** (only `token`, `dealer`, `dealerLogo`, `theme`, `uiLanguage`, `knowledgeBase`). |
| `frontend/src/pages/auth/Login.tsx` | Calls `authApi.login/register/googleLogin` and stores the result via `setAuth(token, dealer)`. |

### 4.2 How `req()` works

```ts
const BASE = import.meta.env.VITE_API_URL ?? '';

async function req<T>(path: string, options?: RequestInit): Promise<T> {
  const token = getToken();                    // reads localStorage["agrodesk-auth"].state.token
  const res = await fetch(`${BASE}${path}`, {
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options?.headers,
    },
    ...options,
  });
  if (!res.ok) {
    const err = await res.json().catch(() => ({ error: res.statusText }));
    throw new Error(err.error ?? `HTTP ${res.status}`);
  }
  return res.json();
}
```

Consequences to keep in mind when calling the API from new UI code:

- Bodies must be passed as `JSON.stringify(...)` with the right `method`.
- `req()` always calls `res.json()`. **Do not use it for binary/XML/plain-text
  responses** (e.g. `GET /api/documents/tally-export` returns XML; it is opened
  via a URL or `fetch` directly instead).
- Errors throw `Error(err.error ?? "HTTP <status>")`. When the backend returns a
  Zod issue array as `error`, `new Error(array)` stringifies poorly — display
  errors defensively.
- There is no automatic token refresh or global 401 redirect; callers catch the
  thrown error and decide what to do.

### 4.3 Usage pattern

```ts
import { api } from '../lib/api';
import { useApi } from '../lib/useApi';

const { data, loading, error, refetch } = useApi(
  () => api.contacts.list(dealerId, { status: 'hot', limit: 50 }),
  [dealerId],
);
// data?.contacts, data?.total
```

Direct `fetch` is used only for special cases: AI listing (custom modal flow),
Tally XML download, and creating an accountant in `AIAccountant.tsx`.

### 4.4 Adding a frontend call for a new endpoint

1. Add a method to the relevant namespace object in `frontend/src/lib/api.ts`
   (e.g. `contacts.followUp: (id: string) => req(...)`).
2. Build query strings with `URLSearchParams` and filter out `undefined`/`null`.
3. Call it through `useApi` for reads, or `await` inside a handler for mutations,
   then `refetch()`.
4. Never read/send the token manually — `req()` already attaches it.

---

## 5. Backend API conventions

### 5.1 Request pipeline (`backend/src/index.ts`)

Order of middleware matters:

1. **Sentry** initialized first (if `SENTRY_DSN` set).
2. **Required env validation** — process exits if `DATABASE_URL`, `JWT_SECRET`
   or `GEMINI_API_KEY` is missing. In production, `TWILIO_AUTH_TOKEN` and
   `EXOTEL_WEBHOOK_TOKEN` are also mandatory (webhooks fail closed).
3. **Swagger UI + OpenAPI spec** mounted at `/api/docs` and `/api/openapi.json`
   *before* Helmet so inline scripts are not blocked by CSP.
4. **Helmet** security headers.
5. **CORS** — exact-origin allowlist with `credentials: true`:
   - Dev: `http://localhost:5173`, `http://localhost:3000`,
     `http://localhost:<PORT>`, `http://127.0.0.1:<PORT>`.
   - All environments: comma-separated `FRONTEND_URL` and `EXTRA_CORS_ORIGINS`.
   - Requests with **no** `Origin` header (curl, webhooks, server-to-server) are allowed.
   - Trailing slashes/casing are normalised. In production `FRONTEND_URL` must be set.
6. **Body parsers** — `express.json({ limit: '10mb' })` and `urlencoded`.
7. **Global rate limiter** — 300 requests / 15 min / IP.
8. **Routers** — auth, domain routes (with `authMiddleware`, usually `demoGuard`),
   webhooks, support voice, AI, jobs, media.

### 5.2 Response conventions

| Situation | Status | Body |
|---|---|---|
| Read success | `200` | resource object, often with `total` for lists |
| Create success | `201` | `{ <entity>, success: true }` (auth register, contacts, campaigns, recovery, tractors, support requests, conversations, documents, accountants) |
| Update/delete success | `200` | `{ <entity>?, success: true }` |
| Validation error (Zod) | `400` | `{ "error": [ { "code", "path", "message", … } ] }` |
| Not found / cross-tenant | `404` | `{ "error": "Not found" }` |
| Unauthorized | `401` | `{ "error": "Authorization required" }` or `"Invalid or expired token"` |
| Forbidden | `403` | e.g. legal-hold case contact, bad webhook signature/token |
| Payload too large | `413` | `{ "error": "File too large (max ~8MB)" }` |
| Rate limited | `429` | `{ "error": "Too many requests, please try again later." }` (wording varies per limiter) |
| Unhandled error | `500` | `{ "error": "Internal server error" }` |

Validation is done with **Zod** inside each route; `.parse(req.body)` throws a
`ZodError`, which routes catch and return as HTTP 400. Unknown fields are
stripped by default. Dates may be sent as ISO strings and are transformed with
`new Date(...)`.

### 5.3 Media and non-JSON responses

| Endpoint | Response |
|---|---|
| `GET /api/documents/tally-export?period_month=YYYY-MM` | `application/xml` attachment (`agrodesk-tally-<period>.xml`) |
| `GET /api/audio/:id` | raw audio (`audio/wav`), in-memory store, expires |
| `GET /api/exoml/:id` | `text/xml` ExoML `<Play>` + `<Hangup>` |
| Webhooks (`/api/webhooks/*`, `/api/telephony/answer`, `/api/support/voice/*`) | TwiML / Plivo XML with `text/xml` |

### 5.4 Rate limits

| Scope | Window | Max | Response message |
|---|---|---|---|
| Global (all `/api/*`) | 15 min | 300 / IP | `Too many requests, please try again later.` |
| `/api/auth/*` | 15 min | 20 / IP | `Too many authentication attempts, please try again later.` |
| `/api/ai/script`, `/api/ai/listing`, `/api/ai/respond` | 1 min | 10 / IP | `AI rate limit reached, please wait a moment.` |

`app.set('trust proxy', 1)` is set for Railway's single proxy hop so limits key
on the real client IP. Do not increase it without matching infrastructure.

### 5.5 Backend file map

| Path | Responsibility |
|---|---|
| `src/index.ts` | App setup, middleware, public/AI/job routes, media, telephony answer, Exotel status webhook |
| `src/routes/auth.ts` | Login, register, Google, me, profile |
| `src/routes/contacts.ts` | Leads, consent opt-in/out, DPDP export/erase |
| `src/routes/campaigns.ts` | Campaigns, campaign contacts, status, progress |
| `src/routes/recovery.ts` | Recovery cases, contact logging, bulk queue |
| `src/routes/tractors.ts` | Used tractor inventory + urgency scoring |
| `src/routes/dashboard.ts` | Metrics, activity (agent jobs), charts |
| `src/routes/documents.ts` | Bill upload/OCR, confirm, accountants, Tally export, send-to-accountant |
| `src/routes/conversations.ts` | Message history, context summary, stats |
| `src/routes/onboarding.ts` | Setup wizard steps |
| `src/routes/support.ts` | Support tickets + staff routing settings |
| `src/services/support/voiceIntake.ts` | Plivo IVR: answer → capture → transfer-status |
| `src/routes/webhooks.ts` | Twilio inbound WhatsApp / voice / SMS / WhatsApp-support |
| `src/middleware/auth.ts`, `demoGuard.ts` | JWT verification, demo simulation |
| `src/lib/*` | Provider clients and helpers (`llm`, `sarvam`, `whatsapp`, `sms`, `exotel`, `s3`, `ocr`, `tally`, `queue`, `quietHours`, `usageLimits`, `platformConfig`, `audioStore`) |
| `src/telephony/*` | Plivo/Exotel adapters, streaming bridge, voice engine, STT/TTS/responder |
| `src/worker.ts` | Bull queue consumer for all agent jobs |
| `openapi.json` | OpenAPI 3.0.3 spec served by Swagger UI |

---

## 6. Endpoint reference

Legend: **Auth** = `Authorization: Bearer <JWT>` required. **Demo** = `demoGuard`
applies (destructive/outbound calls may be simulated for demo accounts).

### 6.1 Health & docs (public)

| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Service + DB probe (`SELECT 1`) → `{ status, service, version, db, timestamp }` |
| GET | `/api/openapi.json` | Raw OpenAPI spec |
| GET | `/api/docs` | Swagger UI (persists the Authorize token in the browser) |

### 6.2 Contacts (CRM) — Auth + Demo

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/contacts` | query: `status?`, `search?`, `limit?=50`, `offset?=0` | `{ contacts, total }`, sorted by score desc then updated_at. `status=all` disables filter. Search matches name/village (insensitive) or phone. |
| GET | `/api/contacts/:id` | — | `{ contact }` |
| POST | `/api/contacts` | `{ name*, phone* (≥10), email?, village?, district?, state?, language?="mr", lead_status?="new", score?=0 (0–100), tags?=[], opt_in_whatsapp?=false, opt_in_sms?=false, opt_in_call?=false }` | `201 { contact, success }` |
| PATCH | `/api/contacts/:id` | any subset of the create schema | `{ contact, success }` |
| DELETE | `/api/contacts/:id` | — | `{ success }` (simulated in demo) |
| POST | `/api/contacts/:id/opt-in` | `{ channel: "whatsapp"\|"sms"\|"call", source?="manual" }` | Sets flag + inserts a `Consent` row. `{ success, channel, opted_in_at }` |
| POST | `/api/contacts/:id/opt-out` | `{ channel }` | Clears flag + stamps `opt_out_at`. `{ success, channel, opted_out_at }` |
| GET | `/api/contacts/:id/export` | — | DPDP access export: `{ exported_at, contact, consent_history, communication_history }` |
| POST | `/api/contacts/:id/erase` | — | DPDP erasure: anonymises contact, overwrites conversation content, deletes consents. `{ success, erased_at, contact_id }` |

### 6.3 Campaigns — Auth + Demo

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/campaigns` | query: `status?` | `{ campaigns, total }` |
| GET | `/api/campaigns/:id` | — | `{ campaign }` |
| POST | `/api/campaigns` | `{ name*, goal?="", channels?=["voice"], language?="mr", total_contacts?=0, script_voice?, script_whatsapp?, script_sms? }` | `201 { campaign, success }` |
| PATCH | `/api/campaigns/:id` | `{ name?, goal?, channels?, language?, script_voice?, script_whatsapp?, script_sms? }` | `{ campaign, success }` |
| DELETE | `/api/campaigns/:id` | — | `{ success }` |
| GET | `/api/campaigns/:id/contacts` | — | `{ contacts, total }` attached to the campaign |
| POST | `/api/campaigns/:id/contacts` | `{ contact_ids: string[] }` (1–500) | Deduped upsert; only contacts owned by the dealer attach. `{ campaign, added, success }` |
| DELETE | `/api/campaigns/:id/contacts/:contact_id` | — | Detaches one contact, recomputes `total_contacts`. `{ campaign, success }` |
| PATCH | `/api/campaigns/:id/status` | `{ status: "idle"\|"running"\|"paused"\|"completed" }` | `{ campaign, success }` |
| PATCH | `/api/campaigns/:id/progress` | `{ sent?, responses?, interested? }` | Atomically increments counters. `{ campaign, success }` |

### 6.4 Money Recovery — Auth + Demo

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/recovery` | query: `stage?`, `status?="active"` | `{ cases, total, total_due }`; sorted by amount desc, due date asc |
| POST | `/api/recovery` | `{ customer_name*, phone* (≥10), amount_due* (positive int), due_date* (ISO), escalation_stage?="gentle" (gentle\|firm\|stern\|legal), ptp_date?, ptp_amount? }` | `201 { case, success }` |
| PATCH | `/api/recovery/:id` | `{ escalation_stage?, ptp_date?, ptp_amount?, status? ("active"\|"resolved"\|"written_off") }` | `{ case, success }` |
| POST | `/api/recovery/:id/contact` | `{ channel: "voice"\|"whatsapp"\|"sms"\|"email", outcome?="", script? }` | Appends `channel_history`. **`403` if case is in `legal` stage** (legal hold). For `voice`/`whatsapp` also creates + enqueues an `AgentJob` (`voice_call`/`whatsapp`); response `{ success, case, queued }`. Demo: simulated. |
| POST | `/api/recovery/bulk` | `{ channels?=["voice","whatsapp"] }` | Queues `money_recovery` jobs for all active non-legal cases. `{ success, queued, cases }`. Demo: simulated. |

### 6.5 Used Tractors — Auth + Demo

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/tractors` | query: `status?` | `{ tractors, total }`, urgency score desc |
| GET | `/api/tractors/:id` | — | `{ tractor }` |
| POST | `/api/tractors` | `{ make*, model*, year* (1990…next year), hours* (≥0), asking_price*, cost_price*, condition?="good" (excellent\|good\|fair\|poor), photos?=[] }` | `201 { tractor, success }`; computes initial urgency score |
| PATCH | `/api/tractors/:id` | partial of create schema | Recomputes urgency score. `{ tractor, success }` |
| PATCH | `/api/tractors/:id/status` | `{ status: "available"\|"reserved"\|"sold" }` | `{ tractor, success }` |
| PATCH | `/api/tractors/:id/description` | `{ description }` | Saves AI-generated listing description (`ai_description`) |
| POST | `/api/tractors/urgency-refresh` | — | Increments `days_on_lot` and recalculates score for this dealer's available tractors. `{ success, updated }` |

Urgency score formula (`calcUrgencyScore`): `min(50, floor(days/2))` + hours
bonus (`>4000h: 30`, `>3000h: 20`, `>2000h: 10`) + condition bonus (`poor: 20`,
`fair: 10`), capped at 99.

### 6.6 Dashboard — Auth + Demo

| Method | Path | Input | Returns |
|---|---|---|---|
| GET | `/api/dashboard/metrics` | — | `{ total_leads, new_leads_today, active_campaigns, pending_recovery, recovery_amount, used_tractors, monthly_sales, calls_today, whatsapp_today, conversion_rate }` |
| GET | `/api/dashboard/activity` | query: `limit?=20` | `{ activity }` — latest `AgentJob` rows for the dealer |
| DELETE | `/api/dashboard/activity` | — | Clears `pending`/`queued`/`failed` jobs → `{ success, cleared }` |
| GET | `/api/dashboard/charts` | — | `{ salesTrend[6 months], channels, weekly[4 weeks], trends }` |

### 6.7 Conversations — Auth

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/conversations` | query: `contact_id?`, `campaign_id?`, `channel?`, `limit?=50` | `{ conversations, total }` |
| GET | `/api/conversations/context/:contact_id` | — | Last 10 messages newest-first + `summary` string formatted for AI prompt injection |
| POST | `/api/conversations` | `{ contact_id*, campaign_id?, channel*: "whatsapp"\|"voice"\|"sms"\|"email", direction?="outbound", content*, status?="sent", twilio_sid?, duration_sec?, media_url? }` | `201 { conversation, success }`; updates contact `last_contact` |
| GET | `/api/conversations/stats` | — | Last 30 days: `{ total, sent, responses, interested, byChannel, byIntent, byDay }` |

### 6.8 Documents / AI Accountant — Auth + Demo

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/documents` | query: `period_month?=YYYY-MM` | `{ documents, total }` |
| POST | `/api/documents` | `{ category*, period_month*, filename?, file_url? }` | `201 { document, success }` — metadata-only row |
| POST | `/api/documents/upload` | `{ category*, period_month*, filename?, file_base64?, mime_type? }` | Base64 without `data:` prefix; decoded limit ~8 MB (`413` over). Uploads to S3 if configured, else stores a `data:` URL inline. Images run OCR via Gemini vision (`ocr_data`). `201 { document, success }` |
| GET | `/api/documents/tally-export` | query: `period_month*` | XML attachment built from `confirmed` documents; marks them `tally_synced`. `404` if none confirmed. |
| PATCH | `/api/documents/:id/confirm` | — | `{ document, success }` |
| DELETE | `/api/documents/:id` | — | `{ success }` |
| POST | `/api/documents/send-to-accountant` | `{ accountant_id*, period_month* }` | Creates + enqueues a `send_to_accountant` job. `{ success, sent, to }`. Demo: simulated. |
| GET | `/api/documents/accountants` | — | `{ accountants }` |
| POST | `/api/documents/accountants` | `{ name*, phone*, email*, tally_enabled?=false, is_default?=false }` | `201 { accountant, success }`; if default, unsets others |

### 6.9 Onboarding — Auth

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/onboarding/brands` | — | `{ brands }` active catalog; self-seeds the built-in brand list if empty |
| GET | `/api/onboarding/status` | — | `{ dealer, checklist: { profile, brands, plan }, complete }` |
| PATCH | `/api/onboarding/profile` | `{ name?, city?, district?, state?, gst_number?, business_type? ("authorized_dealer"\|"reseller"\|"both"), logo_url?, language? }` | `{ dealer, success }`; bumps `onboarding_step` to ≥1 |
| PATCH | `/api/onboarding/brands` | `{ brand_ids: string[] }` (max 50) | Unknown IDs are dropped. `{ dealer, success }`; step ≥2 |
| PATCH | `/api/onboarding/plan` | `{ plan: "starter"\|"growth"\|"pro" }` | `{ dealer, success }`; step ≥3 |
| POST | `/api/onboarding/complete` | — | Requires `city` and `district` set (`400` otherwise). Sets `onboarding_status: "active"`, step 4. |

### 6.10 Support Intake — Auth + Demo

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| GET | `/api/support/requests` | query: `status? (NEW\|SEEN\|IN_PROGRESS\|DONE)`, `type? (SERVICE\|REPAIR\|OTHER\|UNSURE)`, `page?=1` | `{ requests, total, page, pageSize: 20 }`; includes `contact` and `machine` |
| POST | `/api/support/requests` | `{ phone* (≥6), note*, type?="OTHER", note_en?, caller_name?, contact_id?, machine_id? }` | Manual ticket (`channel: "MANUAL"`), routed via routing config. `201 { request, success }` |
| GET | `/api/support/requests/:id` | — | `{ request }` with full `contact` and `machine` |
| PATCH | `/api/support/requests/:id` | `{ status?, machineId?, type? }` | `SEEN` stamps `seen_at`, `DONE` stamps `closed_at`; changing `type` re-routes. `{ request, success }` |
| GET | `/api/support/summary` | — | `{ newCount, untransferredCount, oldestNewAt }` |
| GET | `/api/support/routing` | — | `{ routing }` (saved row or an unsaved default: office hours `09:00`–`19:00`) |
| PUT | `/api/support/routing` | `{ mechanic_phone?, technician_phone?, dealer_phone?, office_hours_start?, office_hours_end? }` (`HH:MM`) | Upserts settings. `{ routing, success }` |

Routing rules (`services/support/router.ts`): `SERVICE`/`REPAIR` → mechanic,
`OTHER` → technician, `UNSURE` → dealer, each falling back down the chain to the
dealer phone and finally `null` (ticket still saved). Routing keys are
`mechanic_phone`, `technician_phone`, `dealer_phone`.

### 6.11 AI endpoints — Auth, AI rate limit (10/min/IP)

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| POST | `/api/ai/script` | `{ type*, language?="mr", context? }` | `{ script, type, language, generated_at }`. Script types: `cold_call_new`, `cold_call_used`, `follow_up`, `recovery_gentle`, `recovery_firm`, `recovery_legal`, `whatsapp_intro`, `whatsapp_offer`, `inbound_response`. Uses dealer name/city/district/brands in the prompt. |
| POST | `/api/ai/listing` | `{ tractor*: { make, model, year, hours, condition, asking_price, id? } }` | `{ description }`; if `tractor.id` is supplied, saves it to `used_tractor.ai_description`. |
| POST | `/api/ai/respond` | `{ message*, history?: [{ role, content }], context?, language?="mr", contact_id? }` | `{ reply, language }`. Loads last 10 conversations for `contact_id` as context; if `contact_id` is given, logs inbound + outbound WhatsApp conversation rows. Languages: `mr`, `hi`, `en`. |

All three call `geminiText` (`src/lib/llm.ts`). Gemini is the only LLM code
path; `GEMINI_API_KEY` is required at boot.

### 6.12 Agent Jobs — Auth (`POST` also Demo)

| Method | Path | Input | Returns / notes |
|---|---|---|---|
| POST | `/api/jobs` | `{ agent_type*, payload?, scheduled_for? (ISO datetime) }` | Creates an `AgentJob` and enqueues it on Bull (`delay = scheduled_for - now`, plus TRAI quiet-hours deferral). `{ job, success }`. Demo: simulated. |
| GET | `/api/jobs` | query: `status?`, `agent_type?` | `{ jobs }` — latest 100 jobs for the dealer |

Supported `agent_type` values handled by `worker.ts` and their payloads:

| `agent_type` | Payload | Behaviour |
|---|---|---|
| `voice_call` | `{ contact_id, script?, campaign_id?, language? }` or `{ case_id, script?, escalation_stage? }` | Streaming mode (default): places a Plivo live AI call, greeting from `script` or generated. One-way mode: generates TTS, stores audio, places Exotel call via `/api/exoml/:id`. Requires `opt_in_call` for contacts; consumes `ai_calls` quota. |
| `whatsapp` | `{ contact_id, message }` (or `script`) or `{ case_id, message?, escalation_stage? }` | Sends via Twilio WhatsApp (`sendWhatsApp`). Requires `opt_in_whatsapp` for contacts; consumes `whatsapp_msgs` quota; logs conversation + consent. |
| `sms` | `{ contact_id, template_key?="cold_call_followup", variables?: string[] }` | Sends DLT template via MSG91. Requires `opt_in_sms`; consumes `sms` quota. |
| `money_recovery` | `{ case_id, channels?: string[], escalation_stage?, script_voice?, script_whatsapp? }` | Sends across `voice` (Exotel one-way flow), `whatsapp`, `sms`; appends `channel_history`. |
| `send_to_accountant` | `{ accountant_id, period_month, document_ids: string[] }` | Sends the accountant a WhatsApp summary of the period's documents (failure is logged, non-fatal) and marks those documents `confirmed: true`. |
| `support_notify` | `{ request_id }` (enqueued internally after a support ticket is created) | Alerts routed staff via WhatsApp template (`WHATSAPP_TPL_SUPPORT_NOTIFY`) with SMS fallback (`support_notify` DLT template). |

Job lifecycle: `AgentJob.status` moves `pending` → `queued`/`running` →
`completed` / `failed` (with `attempts`, `error`, `completed_at`). Bull options:
3 attempts, exponential backoff 60 s (1m/2m/4m), keeps last 100 completed and
200 failed. Queue name: `agrodesk:agent-jobs` on `REDIS_URL`.

### 6.13 Public media & telephony callbacks (no JWT)

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/audio/:id` | none (unguessable UUID) | Serves TTS audio from the in-memory `audioStore`; `404` if missing/expired |
| GET | `/api/exoml/:id` | none | Returns ExoML XML that plays `/api/audio/:id` and hangs up (Exotel fetches this when the call connects) |
| POST | `/api/telephony/answer` | none | Plivo answer URL for AI voice calls. Accepts query/body: `dealershipId`, `contactId`, `language`, `greeting`, `contactName`, `dealerName`, `dealerCity`. Stashes long params in memory and returns `<Stream>` XML pointing at `TELEPHONY_PUBLIC_WSS_URL` with a short `token`. Returns `<Response/>` with 503 if `TELEPHONY_PUBLIC_WSS_URL` is unset. |

The media WebSocket is mounted at **`/telephony/stream`** on the same HTTP
server (not under `/api`). Pipeline: Plivo audio → Sarvam STT → Gemini →
Sarvam TTS → Plivo. If the selected telephony provider is not configured the
bridge is skipped with a warning and the API still boots.

### 6.14 Webhooks (no JWT — verified by signature/token)

| Method | Path | Security | Handles |
|---|---|---|---|
| POST | `/api/webhooks/whatsapp` | Twilio signature | Inbound WhatsApp for the AI Salesman. Matches dealer by `To` number and contact by `From`; labels sentiment/intent with Gemini; writes conversation; boosts contact score/lead status; replies `200 <Response/>` immediately then sends an AI auto-reply in the background. |
| POST | `/api/webhooks/voice` | Twilio signature | Twilio call status callbacks (`CallSid`, `CallStatus`, `From`, `To`, `Duration`, `TranscriptionText`). Only terminal statuses are stored as conversations; maps status to `answered`/`missed`/`failed`. |
| POST | `/api/webhooks/sms` | Twilio signature | Inbound SMS: logs conversation, labels sentiment/intent, increments contact score. |
| POST | `/api/webhooks/whatsapp-support` | Twilio signature | Support Intake WhatsApp channel. Idempotent on `MessageSid`. Voice notes (`audio/*`) are transcribed via Sarvam; images are stored to S3 if configured. Ticket is created **before** ack/notify; demo dealers get no outbound replies/notifications. |
| POST | `/webhooks/exotel/call-status?token=…` | `EXOTEL_WEBHOOK_TOKEN` query token | Exotel terminal call status → updates matching `AgentJob` by `idempotency_key` containing `CallSid`. **Note:** this path is `/webhooks/...`, not `/api/webhooks/...`. |

Twilio signature validation (`twilioWebhookAuth` in `index.ts`):
- Header `X-Twilio-Signature`, HMAC-SHA1 over the full request URL plus
  alphabetically sorted POST params concatenated as `key + value`.
- If `TWILIO_AUTH_TOKEN` is unset: requests pass with a warning in development,
  and get `503` in production (fail closed).
- `EXOTEL_WEBHOOK_TOKEN` behaves the same via `?token=`.

### 6.15 Support voice IVR (Plivo XML)

Mounted at `/api/support/voice`, gated by `?token=<SUPPORT_VOICE_TOKEN>`
(dev skips if unset; production returns `503` if unset, `403` if wrong).

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/support/voice/answer` | Plivo Answer URL. Identifies the dealer from `To`, speaks consent + greeting (TTS via Sarvam, stored at `/api/audio/:id`), returns `<Record>` pointing to `/capture`. |
| POST | `/api/support/voice/capture` | Receives `RecordUrl`, downloads + transcribes in Marathi, creates the ticket via `handleIntake` **first**, then repeats the note and either `<Hangup/>` (outside office hours, demo, or no routed phone) or `<Dial>` to the routed staff number with action `/transfer-status`. |
| POST | `/api/support/voice/transfer-status` | `DialStatus` callback. If connected (`completed`/`answer`/`ANSWER`), marks the ticket `transferred: true`, `IN_PROGRESS`; otherwise speaks a reassurance message. |

> ⚠️ **Known caveat:** in `backend/src/index.ts`, `app.use('/api/support', authMiddleware, demoGuard, supportRouter)` is registered **before** `app.use('/api/support/voice', supportVoiceRouter)`. Because the protected mount also matches `/api/support/voice/*`, `authMiddleware` runs first and unauthenticated Plivo callbacks receive `401` before reaching the token check. To make voice IVR reachable by Plivo, mount `supportVoiceRouter` **before** the protected `/api/support` router.

---

## 7. Worker & async processing

`backend/src/worker.ts` consumes jobs from the Bull queue. On pickup it:

1. Checks TRAI quiet hours for consumer-facing types (`voice_call`, `whatsapp`,
   `sms`, `money_recovery`). Jobs enqueued inside quiet hours are already
   deferred at enqueue time (`lib/queue.ts` → `msUntilAllowedWindow`); the worker
   re-checks as a safety net and re-defers jobs that slipped across 21:00 IST.
2. Marks the `AgentJob` as `running` and increments `attempts`.
3. Dispatches by `agent_type` (see table in §6.12).
4. Marks the job `completed` or `failed` (error truncated to 500 chars).

Provider-side gates enforced by the worker/lib layer:

- **Consent**: contacts must have `opt_in_call` / `opt_in_whatsapp` / `opt_in_sms`;
  successful sends upsert a `Consent` row.
- **Quiet hours**: 21:00–09:00 IST, resume 09:05 IST (`lib/quietHours.ts`).
- **Plan quotas**: `consumeQuota` against `platform_config.plan_limits` for
  `ai_calls`, `whatsapp_msgs`, `sms` (fail-open if limits are unreadable).
  Point-in-time caps `contacts_per_dealer` and `campaigns_active` are available
  in `lib/usageLimits.ts`.
- **Phone normalisation**: Plivo requires E.164 (`+91XXXXXXXXXX`), Exotel uses
  `0XXXXXXXXXX`, Twilio WhatsApp uses `whatsapp:+91XXXXXXXXXX`, MSG91 uses
  `91XXXXXXXXXX`.

The worker is started separately from the API (`npm run worker` /
`railway.worker.toml`). Without a worker running, jobs remain in Postgres and
Redis and nothing is dialled or sent.

---

## 8. Third-party integrations

| Integration | Used for | Code | Required env vars | Notes |
|---|---|---|---|---|
| **Google Gemini** | All LLM features: AI script/listing/respond, sentiment+intent labelling, inbound auto-reply, OCR, voice agent responses/greetings | `src/lib/llm.ts`, `src/lib/ocr.ts`, `src/telephony/voice/responder.ts` | `GEMINI_API_KEY` (required at boot), `GEMINI_MODEL` (default `gemini-2.5-flash`) | REST calls to `generativelanguage.googleapis.com/v1beta`. Supports plain, SSE streaming, and vision. |
| **Sarvam AI** | TTS for calls/IVR and STT for voice notes/IVR/voice agent | `src/lib/sarvam.ts`, `src/telephony/voice/{tts,ttsStream,stt}.ts` | `SARVAM_API_KEY`; optional `SARVAM_TTS_MODEL` (`bulbul:v2`), `SARVAM_TTS_SPEAKER`, `SARVAM_TTS_PACE`, `VOICE_TTS_MODE` (`streaming`\|`rest`) | Language map `mr→mr-IN` etc. TTS returns 8 kHz WAV, chunked at 450 chars. STT uses `saarika:v2`. |
| **Twilio WhatsApp** | Outbound WhatsApp messages and approved templates; inbound webhooks; media download | `src/lib/whatsapp.ts`, `src/routes/webhooks.ts` | `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `WHATSAPP_PHONE_ID` (digits, e.g. `91XXXXXXXXXX`), `TWILIO_AUTH_TOKEN` (also webhook validation), `WHATSAPP_TPL_SUPPORT_NOTIFY` (Content SID `HX…`) | `sendWhatsApp` (free-form, 24h window) and `sendWhatsAppTemplate` (Content API with `{{1}}…` variables). |
| **MSG91 SMS** | DLT-compliant transactional SMS | `src/lib/sms.ts` | `MSG91_AUTH_KEY`, `MSG91_SENDER_ID` (default `AGRODS`), `DLT_TPL_COLD_FOLLOWUP`, `DLT_TPL_RECOVERY_GENTLE`, `DLT_TPL_RECOVERY_FIRM`, `DLT_TPL_WA_UNAVAILABLE`, `DLT_TPL_SUPPORT_NOTIFY` | Each template ID must be DLT-registered; sends fail with a clear error until set. Templates: `cold_call_followup`, `recovery_gentle`, `recovery_firm`, `whatsapp_unavailable`, `support_notify`. |
| **Plivo** (primary telephony) | Bidirectional streaming AI voice calls, support IVR XML | `src/telephony/adapters/plivo.ts`, `src/telephony/bridge.ts`, `src/services/support/voiceIntake.ts` | `PLIVO_AUTH_ID`, `PLIVO_AUTH_TOKEN`, `PLIVO_FROM_NUMBER` (E.164), `TELEPHONY_PROVIDER=plivo`, `TELEPHONY_PUBLIC_WSS_URL`, `VOICE_CALL_MODE=streaming` | Worker builds `answerUrl` → `/api/telephony/answer`; provider streams audio to `/telephony/stream`. |
| **Exotel** (alternative telephony) | Legacy one-way `<Play>` calls; call status webhook; recovery voice channel | `src/lib/exotel.ts`, `src/telephony/adapters/exotel.ts`, `src/worker.ts` | `EXOTEL_API_KEY`, `EXOTEL_API_TOKEN`, `EXOTEL_SID`, `EXOTEL_PHONE`, `EXOTEL_WEBHOOK_TOKEN` (required in prod) | `placeCall` → Exotel fetches `/api/exoml/:id` → plays `/api/audio/:id` → posts to `/webhooks/exotel/call-status?token=…`. |
| **Telephony selection** | Picks adapter | `src/lib/platformConfig.ts`, `src/telephony/bridge.ts` | `TELEPHONY_PROVIDER` fallback | The ops "Sovereign Vault" writes `platform_config` rows (`providers`, `plan_limits`); backend caches for 30 s and fails open. Valid voice providers: `plivo`, `exotel`. |
| **AWS S3** | Bill/receipt storage and support photo storage | `src/lib/s3.ts` | `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_BUCKET`, `AWS_REGION` (default `ap-south-1`) | Optional; falls back to inline `data:` URLs (bills) or original Twilio media URL (support). |
| **Google Sign-In** | Dealer Google login | `src/routes/auth.ts`, `frontend/src/pages/auth/Login.tsx`, `frontend/src/main.tsx` | `GOOGLE_CLIENT_ID` (backend), `VITE_GOOGLE_CLIENT_ID` (frontend) | Backend verifies the Google ID token via `google-auth-library`. |
| **Redis + Bull** | Job queue between API and worker | `src/lib/queue.ts` | `REDIS_URL` (default `redis://localhost:6379`) | Queue `agrodesk:agent-jobs`. Redis errors are logged non-fatally. |
| **Sentry** | Error tracking + request traces | `src/index.ts`, `src/worker.ts` | `SENTRY_DSN` | Initialized before other imports; API traces sampled at 0.1, worker at 0. |
| **Tally** | Accounting export | `src/lib/tally.ts`, `src/routes/documents.ts` | none | Generates Tally-importable XML from confirmed documents for manual import (no live Tally connectivity). |
| **PostgreSQL** | Primary datastore | `prisma/schema.prisma`, `src/lib/prisma.ts` | `DATABASE_URL` (required at boot) | Prisma ORM. |

---

## 9. Compliance built into the API

- **Consent / DPDP Act 2023**: opt-in and opt-out are explicit endpoints that
  maintain the `consents` table; `GET /api/contacts/:id/export` and
  `POST /api/contacts/:id/erase` implement access and erasure.
- **TRAI / DLT**: SMS only goes out with a registered template ID from
  `DLT_TEMPLATES`; sender ID defaults to `AGRODS`.
- **TRAI quiet hours**: 21:00–09:00 IST — outbound jobs are deferred at enqueue
  time and re-checked by the worker.
- **Legal hold**: a recovery case at `legal` escalation stage rejects direct
  contact (`403`) and is excluded from bulk recovery.
- **Demo safety**: `demoGuard` prevents real dials/messages and deletes for demo
  dealers while returning simulated success.
- **Webhook security**: Twilio HMAC-SHA1 signatures; Exotel and support voice use
  shared tokens; all fail closed in production.
- **Tenant isolation**: every query is scoped to `dealer_id` from the JWT.

---

## 10. OpenAPI / Swagger docs

- The spec lives at `backend/openapi.json` (OpenAPI 3.0.3) and is loaded once at
  startup by `backend/src/index.ts`.
- `GET /api/docs` serves Swagger UI (`persistAuthorization: true` so the pasted
  bearer token survives reloads); `GET /api/openapi.json` returns the raw spec.
- Swagger UI is mounted **before** Helmet/CORS so its inline assets load; CORS in
  development includes the API's own origin (`http://localhost:3001`) so
  "Try it out" works from the same origin.
- The `servers` entry in the spec is `http://localhost:3001`. When running the
  API on another host, use the spec against that host (or update `servers`).
- To update docs after changing a route: edit `backend/openapi.json`, keep it
  valid JSON, restart the API, and verify at `/api/docs`.
- **To authorize Swagger:** login with the demo account
  (`+919999999999` / `demo1234`), copy `token`, click **Authorize**, paste the
  token (no `Bearer ` prefix needed — Swagger adds it), then try endpoints.

---

## 11. Environment variables

### Backend (`backend/.env` — see `backend/.env.example`)

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | yes (boot) | PostgreSQL connection string (Prisma) |
| `JWT_SECRET` | yes (boot) | Signs/verifies dealer JWTs |
| `GEMINI_API_KEY` | yes (boot) | Google Gemini LLM + vision |
| `GEMINI_MODEL` | no | Default `gemini-2.5-flash` |
| `PORT` | no | API port, default `3001` |
| `NODE_ENV` | no | `production` enables fail-closed webhook checks and stricter CORS |
| `FRONTEND_URL` | prod | Comma-separated allowed browser origins (required in production) |
| `EXTRA_CORS_ORIGINS` | no | Additional comma-separated allowed origins (preview deploys) |
| `BACKEND_URL` | prod | Public API URL used to build audio/ExoML/IVR callback URLs |
| `TWILIO_AUTH_TOKEN` | prod | Validates `/api/webhooks/*` signatures; also Twilio API auth |
| `TWILIO_ACCOUNT_SID` | WhatsApp | Twilio account SID |
| `WHATSAPP_PHONE_ID` | WhatsApp | WhatsApp sender number digits |
| `WHATSAPP_TPL_SUPPORT_NOTIFY` | support notify | Twilio Content SID (`HX…`) for staff alerts |
| `EXOTEL_WEBHOOK_TOKEN` | prod | Token for `/webhooks/exotel/call-status` |
| `EXOTEL_API_KEY`, `EXOTEL_API_TOKEN`, `EXOTEL_SID`, `EXOTEL_PHONE` | Exotel | Outbound calls |
| `SARVAM_API_KEY` | voice/support | TTS + STT |
| `MSG91_AUTH_KEY`, `MSG91_SENDER_ID` | SMS | MSG91 auth and sender |
| `DLT_TPL_*` | SMS | DLT template IDs (see §8) |
| `GOOGLE_CLIENT_ID` | Google login | Verifies Google ID tokens |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_BUCKET`, `AWS_REGION` | optional | S3 storage |
| `REDIS_URL` | worker | Bull queue connection |
| `SENTRY_DSN` | optional | Error tracking |
| `VOICE_CALL_MODE` | no | `streaming` (Plivo AI, default) or `oneway` (Exotel `<Play>`) |
| `TELEPHONY_PROVIDER` | no | `plivo` (default) or `exotel` |
| `TELEPHONY_PUBLIC_WSS_URL` | streaming | `wss://<host>/telephony/stream` |
| `PLIVO_AUTH_ID`, `PLIVO_AUTH_TOKEN`, `PLIVO_FROM_NUMBER` | Plivo | Streaming calls and IVR |
| `VOICE_TTS_MODE`, `SARVAM_TTS_*`, `VOICE_SYSTEM_PROMPT` | no | Voice tuning overrides |
| `SUPPORT_VOICE_TOKEN` | prod | Token for `/api/support/voice/*` |

### Frontend (`frontend/.env` — see `frontend/.env.example`)

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | API origin (`http://localhost:3001` locally; Railway URL in production) |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth client ID for the sign-in button |

---

## 12. Testing & debugging

### Swagger UI (fastest)

Open `http://localhost:3001/api/docs`, login via `POST /api/auth/login` with the
demo account, authorize, and execute any endpoint.

### curl: end-to-end example

```bash
BASE=http://localhost:3001

# 1. Login → capture token
TOKEN=$(curl -s -X POST $BASE/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"phone":"+919999999999","password":"demo1234"}' | jq -r .token)

# 2. Create a contact
curl -s -X POST $BASE/api/contacts \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Ramesh Patil","phone":"9876543210","village":"Baramati","language":"mr"}'

# 3. List contacts
curl -s "$BASE/api/contacts?limit=10" -H "Authorization: Bearer $TOKEN"

# 4. Generate an AI script (max 10/min)
curl -s -X POST $BASE/api/ai/script \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"type":"cold_call_new","language":"mr"}'

# 5. Queue a voice call job (demo token → simulated)
curl -s -X POST $BASE/api/jobs \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"agent_type":"voice_call","payload":{"contact_id":"<contact id>"}}'

# 6. Health
curl -s $BASE/api/health
```

### Simulating inbound webhooks locally

Twilio signature validation is skipped when `TWILIO_AUTH_TOKEN` is unset in
development, so you can POST directly:

```bash
curl -X POST http://localhost:3001/api/webhooks/whatsapp \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "From=whatsapp:+919876543210" \
  --data-urlencode "To=whatsapp:+919999999999" \
  --data-urlencode "Body=ट्रॅक्टरची किंमत किती?" \
  --data-urlencode "MessageSid=SMtest123"
```

### Automated tests

```bash
cd backend && npm test          # vitest: auth, tenant isolation, validation, quiet hours, support intake
cd frontend && npm test         # vitest: utils, button
```

Covered areas and CI details are in `docs/CICD.md`.

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| `CORS: <origin> not allowed` | Origin missing from `FRONTEND_URL` / `EXTRA_CORS_ORIGINS` (or dev origin in production). Check backend startup log `[cors] allowed origins:`. |
| `401 Authorization required` on all calls | Missing/expired token, or `localStorage["agrodesk-auth"]` cleared. Log in again. |
| `429 Too many requests` | Global (300/15 min), auth (20/15 min), or AI (10/min) rate limit. |
| AI endpoints `500` | Missing/invalid `GEMINI_API_KEY`, or provider error. Check API logs. |
| Jobs stay `pending`, nothing sent | Worker not running, or `REDIS_URL` unreachable; in demo mode jobs are simulated by design. |
| Voice calls not placed | Missing Plivo/Exotel credentials, `TELEPHONY_PROVIDER` mismatch, contact lacks `opt_in_call`, quota reached, or quiet hours deferral. |
| WhatsApp/SMS fails | Missing Twilio/MSG91 credentials, contact not opted in, DLT template not registered, WhatsApp outside 24h window without an approved template, or quota exceeded. |
| Production frontend can't reach API | `VITE_API_URL` not set at build time. |
| Plivo IVR callbacks get `401` | See the support-voice mount-order caveat in §6.15. |

---

## 13. Adding a new API endpoint — checklist

1. **Choose/create a router** in `backend/src/routes/` and export an Express `Router`.
2. **Mount it** in `backend/src/index.ts` with `authMiddleware` (and `demoGuard`
   if it can trigger outbound sends or deletes).
3. **Never accept `dealer_id` from the client** — read `(req as AuthRequest).dealer_id`.
4. **Validate with Zod** (`schema.parse(req.body)`), map `ZodError` to `400`.
5. **Verify ownership** on `:id` routes and return `404 { error: "Not found" }` on mismatch.
6. **Return consistent shapes** (`201 { <entity>, success: true }` on create,
   `{ error }` on failure).
7. **Enqueue long-running or external work** with `enqueueJob(...)`: create an
   `AgentJob` row first, and add a handler in `worker.ts` if it is a new type.
   Remember quiet hours and quotas for consumer-facing sends.
8. **Add a frontend helper** in `frontend/src/lib/api.ts` (and types in
   `frontend/src/types/index.ts`).
9. **Document it** in `backend/openapi.json` (so it appears in `/api/docs`) and
   update the tables in this file.
10. **Add a test** under `backend/src/tests/`, especially for tenant isolation
    and validation.
