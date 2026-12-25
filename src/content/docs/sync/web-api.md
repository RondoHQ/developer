---
title: "Web Server API"
---

The Rondo Sync web server (Fastify on port 3000) exposes a programmatic API for triggering syncs from external systems like Rondo Club.

On srv1, the `rondo-sync-web.service` systemd unit runs as `rondo-sync`
from `/srv/rondo-sync` with `/usr/local/bin/node`. The unit uses
`UMask=0077` to restrict permissions on newly created files.

## Authentication

API endpoints require both the exact Club source IP and a shared API key,
separate from dashboard session authentication. Configure `SYNC_API_SOURCE_IP`
as Club's public egress IP and `SYNC_API_KEY` on the Sync server. The source
check runs before key validation for individual sync, Twelve and club-directory
requests.

Fastify trusts only the immediate `127.0.0.1` proxy hop. Bind it behind nginx;
nginx must append or overwrite the verified client address. Earlier forwarded
hops, `X-Real-IP` and caller-supplied Cloudflare headers cannot authorize a
request. A network move requires updating this binding.

**Header:** `X-Sync-API-Key: {key}`

The key is set via the `SYNC_API_KEY` environment variable on the sync server. Generate one with:

```bash
openssl rand -base64 32
```

| Scenario | Status | Response |
|----------|--------|----------|
| Missing/invalid `SYNC_API_SOURCE_IP` | 503 | `{ ok: false, error: "API source not configured on server" }` |
| Source address mismatch | 403 | `{ ok: false, error: "Forbidden" }` |
| Missing header from allowed source | 401 | `{ ok: false, error: "Missing X-Sync-API-Key header" }` |
| Invalid key | 403 | `{ ok: false, error: "Invalid API key" }` |
| Key not configured on server | 503 | `{ ok: false, error: "API key not configured on server" }` |

## Health endpoints

`GET /health` and `GET /health/sync` are public and require neither API-key nor dashboard-session authentication.

| Route | Purpose | Response |
| --- | --- | --- |
| `/health` | Dashboard server availability | HTTP 200, `{ "status": "ok", "timestamp": "…" }` |
| `/health/sync` | Aggregate completed-run coverage of configured schedules | HTTP 200, `{ "status": "ok" }`, or HTTP 503, `{ "status": "overdue" }` |

Sync health allows one hour of grace for interval jobs and four hours for other jobs. The latest completed run must have started at or after the due slot at that cutoff. Both `success` and `partial` count; a running job alone does not. Disabled/manual schedules and changed schedules before their first eligible slot are exempt. The response contains no pipeline or member details. See [Error monitoring](/architecture/error-monitoring/#sync-health-endpoint) for GlitchTip reporting and Twelve's schedule handling.

## Endpoints

### POST /api/sync/individual

Syncs a single member from Sportlink to Rondo Club. Uses direct Sportlink HTTP reads for fresh person details, parents, functions, committees and free fields, with a lazily created Playwright fallback on thrown read errors, then syncs the member to WordPress. See [HTTP clients](/sync/direct-http-clients/) for the per-read recovery rules. First, a targeted SearchMembers query looks up the exact KNVB ID with union team data enabled; an absent active match is retried with the inactive-member filter. The partial `/general` response is overlaid on this fresh result, so `KernelGameActivities` and `AgeClassDescription` no longer wait for the next bulk import. A missing or ambiguous member, an incomplete activity/age-class response, or a failed search aborts before person updates; an explicitly empty activity clears the previous value. The browser fallback retries a stuck search panel once and can refresh an expired session. Fresh parent data overrides the member's record from the latest full snapshot before parent deduplication, so a newly added parent is created or updated immediately and linked to the child in both directions. Other snapshot members remain available so shared parents retain links to siblings.

**Rate limit:** 5 requests per minute.

**Concurrency:** Only one individual sync can run at a time; this server-side limit remains in place for direct reads and browser fallback.

#### Request

```json
{
  "knvb_id": "12345678"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `knvb_id` | string | Yes | KNVB member ID (4-10 alphanumeric characters, e.g. `SYQG014`) |

#### Responses

**Success (200)**

```json
{
  "ok": true,
  "knvb_id": "12345678",
  "action": "updated",
  "rondo_club_id": 456
}
```

| `action` value | Meaning |
|----------------|---------|
| `created` | New person created in Rondo Club |
| `updated` | Existing person updated |
| `skipped` | No changes detected (member already up to date) |

**Errors**

| Status | Condition | Response |
|--------|-----------|----------|
| 400 | Invalid or missing `knvb_id` | `{ ok: false, error: "Invalid knvb_id: must be 4-10 alphanumeric characters" }` |
| 422 | Member not found in Sportlink data | `{ ok: false, error: "Member not found" }` |
| 429 | Another sync already running | `{ ok: false, error: "Another individual sync is already in progress. Try again in a minute." }` |
| 500 | Internal error | `{ ok: false, error: "Internal sync error" }` |

#### Example

```bash
curl -X POST https://sync.example.com/api/sync/individual \
  -H 'Content-Type: application/json' \
  -H 'X-Sync-API-Key: your-api-key-here' \
  -d '{"knvb_id":"12345678"}'
```

### Twelve on-demand sync

The API-key-protected `GET` and `POST /api/sync/twelve` routes support the [administrator control in Kassaomzet](/integrations/twelve/#on-demand-synchronization). They use the same launcher as the dashboard. `POST` always starts `scripts/sync.sh twelve` without `--scheduled`; request bodies cannot select another pipeline or add arguments. This bypasses opening windows and uses the pipeline's normal recent-data range and checkpoint. Starts are limited to five requests per minute.

A successful launch returns HTTP 200 `{ ok: true, pipeline: "twelve" }`. HTTP 409 means the pipeline is already running. The shared launcher checks both tracked runs and an in-process launch guard, covering the interval before RunTracker creates a record. Launch failures return HTTP 500. Confirm completion through status rather than the launch response.

`GET` returns `{ running, last_run }`, where `last_run` is `null` or `{ id, outcome, started_at }` for the latest Twelve run. `running` includes the launch guard and tracked execution. API-key authentication uses the same 401/403/503 responses described above.

## Configuration

Add to the sync server's `.env`:

```bash
SYNC_API_SOURCE_IP=192.0.2.10       # Replace with the verified Club egress IP
SYNC_API_KEY=your-generated-key-here
```

After adding the key, restart the web server:

```bash
sudo systemctl restart rondo-sync-web
```

The same key must be configured in Rondo Club's `.env` so WordPress can call this endpoint.
For Sync calling WordPress, configure Club's `RONDO_SYNC_SOURCE_IP` and
`RONDO_SYNC_APP_UUID`; see [integration identities](/architecture/security/#sync-service-identity).

## Dashboard pipeline routes

Pipeline history and manual starts use dashboard session authentication, not
`X-Sync-API-Key`. Since Rondo Sync 0.16.1, the overview, route validation and
display names share `PIPELINE_CONFIG` from `lib/dashboard-queries.js`, including
Twelve. Unknown pipeline names return 404; unauthenticated requests redirect to
`/login`.

- `GET /pipeline/:name`: run history, 20 runs per page. `page` must be a positive
  integer or the route returns 400. Twelve history is `/pipeline/twelve`.
- `POST /api/pipeline/:name/start`: launches `scripts/sync.sh` for that pipeline.
  Twelve launches with `['twelve']`, so this is a manual run outside the scheduled
  window checks. Success returns `{ ok: true, pipeline: "twelve" }`; an already
  running pipeline returns 409. Immediate launch failures return 500 and retain
  a per-launch log under `logs/dashboard-launch/`.

A successful launch response does not establish that the import completed;
check the tracked run and its outcome. See [Twelve pipeline](/sync/pipeline-twelve/)
for reconciliation and checkpoint rules.

### Daily overview and session persistence

`GET /dagoverzicht?datum=YYYY-MM-DD` uses dashboard session authentication and
returns HTTP 400 for invalid/future dates. See [Daily Sync overview](/sync/daily-overview/)
for counts, retention and reverse-contact qualification.

The dashboard stores sessions through `lib/session-store.js`. Updates compare
Fastify's generation and expiry atomically, so a stale request cannot restore a
logged-out, regenerated or expired session. Legacy records without generation
metadata may update once using their session ID; missing/stale updates return
`ENOENT` to the session plugin.

## Dashboard schedule forms

`GET /beheer/schedules` and `POST /beheer/schedules` use dashboard session authentication. The POST requires the form's session CSRF token and current configuration revision: missing/wrong CSRF returns 403, validation returns 400 with the draft preserved, and a stale revision returns 409. A valid save redirects to `/beheer/schedules?saved=1`. This form does not use `X-Sync-API-Key`. See [Editable Sync Schedules](/sync/schedules/) for fields, allowed cadences and dispatcher behavior.

## Club address book

These read-only routes use `X-Sync-API-Key` and send
`Cache-Control: private, no-store`. Each has a rate limit of 30 requests per minute.

| Method and path | Contract |
|---|---|
| `GET /api/club-directory?search=Example&field=name` | 2–80 trimmed characters; `field=name|city`, default `name`; `{clubs, total, truncated, fetched_at}` |
| `GET /api/club-directory/{id}` | Seven uppercase letters/digits; `{club, contacts, fetched_at}` after exact identity validation |

The adapter searches all districts, excludes liquidated clubs and returns the first
100 results with the source total. Invalid input returns 400, a missing club 404,
a concurrent directory lookup 429 and source/validation failures 502. API-key
failures retain the authentication statuses above. Unexpected errors omit source
URLs, tokens and response bodies.

`lib/club-directory.js` uses `SportlinkApi` for direct authentication and
address-book JSON reads, without a browser bootstrap. It is an on-demand read service, not a
scheduled sync pipeline. See [Club address book](/features/club-directory/) for
response fields, authentication recovery, idle cleanup and WordPress caching.
