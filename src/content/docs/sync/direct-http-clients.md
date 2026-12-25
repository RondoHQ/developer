---
title: "Sportlink and Sponsit HTTP clients"
description: Direct source reads, authentication caches and browser fallback in Rondo Sync.
---

Rondo Sync reads Sportlink's internal Navajo endpoints through `SportlinkApi`
and Sponsit's Inertia pages through `SponsitApi`. Both use Node's `fetch` without
starting Chromium. Existing Playwright sessions remain available for callers
that supply a browser page and for the fallback paths described below.
Reverse writes to Sportlink still use browser automation.

For endpoint-by-endpoint requests, response fields and examples, see the
[internal Sportlink API reference](/sync/sportlink-api/). It covers every path
identified in the pinned Rondo Sync implementation and records the remaining
upstream schema and write-contract gaps.

See [Daily Sync overview](/sync/daily-overview/#authentication-events) for the
separate login, reuse, refresh and club-recovery counters and read-only CLI report.

## Sportlink authentication and configuration

`lib/sportlink-api.js` implements Keycloak authorization code login with PKCE
(S256), username/password and TOTP. It uses `SPORTLINK_USERNAME`,
`SPORTLINK_PASSWORD` and the Base32 `SPORTLINK_OTP_SECRET` when TOTP is
required. Login also accepts an authorization-code redirect immediately after
the password step. Code exchange and token refresh use the injected `fetchImpl`
transport, including during login and cache recovery.

Club context is resolved through `user/ClubAuthorizations` in the `Generic`
tenant. The client chooses the authorization marked `IsSelected`, falling back
to the first result, and uses its `UnionId` and `ClubId` for subsequent context
(an explicit constructor `union` remains an override). Member and team requests
use that union, such as `KNVB`. An explicit `call('user/ClubAuthorizations')`
also defaults to `Generic` without another context lookup; a per-call `union`
option overrides tenant selection. Navajo requests send Bearer authorization
plus `X-Navajo-Entity`, `X-Navajo-Instance` and `X-Navajo-Locale: nl`.

Tokens are reused across processes through `data/sportlink-tokens.json`.
The client uses the returned expiry times, with defaults of one hour for access
and six hours for refresh tokens, and a 30-second safety margin. Concurrent calls
on one client share pending token acquisition and club-context lookup. Clients
and scheduled jobs using the same cache coordinate renewal through
`<cacheFile>.lock`, then re-read the cache after acquiring it so another job's
fresh tokens can be reused. A usable refresh token is tried before login;
`invalid_grant` permits a new login, while other refresh failures propagate.

Cache writes use a process-specific temporary file and atomic rename, with mode
`0600`. The shared `lib/sportlink-lock.js` helper creates directories with mode
`0700`, waits up to 120 seconds and removes locks older than 180 seconds. Browser
sessions use the same helper with their separate
`data/sportlink-storage-state.lock`; their cache remains
`data/sportlink-storage-state.json`. Keep both caches private and outside Git.

| Optional variable | Default |
|---|---|
| `SPORTLINK_IDP` | `https://idm.sportlink.com` |
| `SPORTLINK_REALM` | `sportlink` |
| `SPORTLINK_CLIENT_ID` | `sportlink-club-web` |
| `SPORTLINK_REDIRECT_URI` | `https://clubweb.sportlink.com/` |
| `SPORTLINK_API_BASE` | `https://clubweb.sportlink.com/navajo/entity/common/clubweb` |
| `SPORTLINK_TOKEN_CACHE` | `data/sportlink-tokens.json` under the working directory |

`call(endpoint, { params, body, method, union })` defaults to GET, or POST when
there is a body. Each Navajo request has a 90-second default timeout. HTTP 401
enters one token-recovery/retry attempt. Each attempt records the token actually
sent. Concurrent 401 responses share renewal, and a late rejection of an old
token can reuse the replacement already acquired by another call. Each retry
sends the current access token. A second 401 throws; callers must still handle
a failed retry.
Non-success responses and Navajo `Error: true` bodies throw errors carrying
`status`, `data` and `endpoint`. `callAll()` runs a bounded pool, defaulting to
eight workers; it is not a global rate limiter.

### Restore a missing club selection

For `NOT_AUTHORIZED_MISSING_CLUB`, the client can restore club context through
`PUT user/SelectClub` in the `Generic` tenant, with `{ ClubId, UnionId }`, before
the caller's browser fallback is needed. This requires one authorization or
exactly one selected authorization, a compatible constructor union, and no
explicit per-call `union`. It validates the returned club and union.

Concurrent failures share one pending selection repair. A selection version
prevents late failures from repeating that repair; a later loss of club context
can be repaired again even with the same access token. The original request is
retried once; a repeated violation or failed selection still propagates.
Ambiguous authorizations do not trigger automatic selection.

## Sportlink operations and fallback

`lib/sportlink-operations.js` provides search, member bundles, team lists and
rosters, discipline cases, address-book reads and photo helpers. Search payloads
come from `FilterMembersSimple` and `FilterMembersExtended`, rather than a
hardcoded form. HTTP 420 with only violation code `102` refetches both models
and retries once. Inactive searches select only `INACTIVE`; targeted searches
try active and inactive records and require an exact relation-code match.

The active bulk member download passes `includeUnionTeams: true`, which sets
`FETCHUNIONTEAMS` to `'true'` in the simple or extended filter model. If neither
model exposes that option, the direct search throws `SearchModelError` instead
of silently omitting bond teams. Each search clones the cached models, so this
opt-in does not change subsequent searches that omit the option.

| Read path | Default and recovery |
|---|---|
| Active/inactive member lists, teams, discipline | Direct first; on failure the step can fall back to its browser path |
| Functions/free fields/invoices | Direct authentication is warmed before processing; startup failure can fall back. Later member failures are collected without switching transport |
| Photos | Direct `MemberHeader` then signed CDN download; per-member failures are collected, rather than automatically retried in Chromium |
| Individual `--fetch` | Direct search/general/functions/free fields first, with a lazily created browser fallback on thrown errors; membership recovery retries selected failures through the browser |
| Player history | Direct unless a shared browser page is supplied; selected membership errors get one bounded retry, with relogin only when a session is supplied |
| Club directory | Direct authentication and JSON reads, without a browser bootstrap |

Step APIs supporting `direct` use `direct: false` to select the browser path and
`direct: true` to prevent automatic fallback. These are JavaScript options,
not newly added CLI flags. A supplied Playwright page preserves the existing
browser reader in the Sportlink steps. Shared callers, including existing
browser-based orchestration, can therefore still use Chromium.

The People pipeline passes its shared `SportlinkSession` to the initial member
download. Browser fallback reuses that session, leaving it open for later
onboarding checks; the pipeline owns closing it. Onboarding registers its source
inventory before acquiring a page and skips browser acquisition when the check
list is empty or `inventoryOnly` is set.

Functions processes up to eight members concurrently on the direct path; its
browser path stays sequential with jitter. Teams are processed sequentially,
with player and staff endpoints fetched together. Team cache replacement occurs
only after every required roster has been validated. `rosters: false` reads
validated lists without writing that cache. Direct photo downloads are sequential
without the browser path's per-member jitter.

## Sponsit authentication and reads

`lib/sponsit-api.js` uses `SPONSIT_URL` (HTTPS), `SPONSIT_USERNAME`,
`SPONSIT_PASSWORD` and, when challenged, `SPONSIT_OTP_SECRET`. The secret can be
Base32 or an `otpauth://` URL. Login reads CSRF metadata and cookies, posts the
credentials, submits the optional two-factor challenge, then validates the
protected `Contacts/Index` component. Subsequent reads send Inertia headers and
the page's version. Requests default to a 30-second timeout.

The direct cookie cache is `data/sponsit-session-cache.json`, with a three-hour
TTL and a protected-page probe before reuse. Cache writes request mode `0600`
and new directories `0700`. It is separate from the browser's
`data/sponsit-storage-state.json`; neither file belongs in Git or logs.

`requestInertia()` and `requestFile()` allow one authentication recovery attempt
for HTTP 401/419, a login redirect or an unexpected content type. Failed reads
retain the `SponsitRequestError` contract; HTTP 429 and server errors are marked
retryable. File downloads require the configured origin, an image content type
and a maximum of 5 MiB by default.

`steps/download-sponsit-contacts.js` uses the direct client by default, falling
back to `SponsitSession` when a direct read fails in automatic mode. It replaces
the local mirror only after downloading a complete snapshot.
`steps/sync-sponsit-to-rondo-club.js` also uses the direct client for sponsor logo
imports, with browser fallback in automatic mode. Both support the JavaScript
`direct` option. Sponsor matching, relationship writes and opt-out rules remain
described in [Sponsor Companies](/features/sponsor-companies/).

## Validation and diagnostics

`test/sportlink-api.test.js` uses an injected transport to cover `Generic`
authorization probes, selected-club context, refreshed-token retries, persistent
401 failures and password-only authorization-code exchange. It also covers
parallel cold starts sharing a cache, concurrent and late 401 responses, and
bounded missing-club recovery. `test/onboarding-merge.test.js` checks that an
empty onboarding inventory does not acquire a browser page. Login errors omit
the redirect URL; keep tokens and authentication URLs with query parameters out
of diagnostic logs.

`test/sponsit-api.test.js` uses a mock transport for password/TOTP login,
Inertia reads, session expiry, rejected login, typed errors and file validation.
`test/club-directory.test.js` covers direct bootstrap and stable error mapping;
`test/team-download-auth.test.js` explicitly selects the browser path for its
relogin tests. These tests do not establish live upstream availability.

`scripts/benchmark-sportlink.js` compares browser and direct workloads and writes
`data/sportlink-benchmark.json`; `scripts/benchmark-login-only.js` refreshes cold
login measurements. They perform real authenticated reads, and some workloads
write local source caches, so they must only run in the authorized server
context. `scripts/generate-sportlink-report.js` renders the saved measurements.
No fixed speedup is guaranteed by the client implementation.
