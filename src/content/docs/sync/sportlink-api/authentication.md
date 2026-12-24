---
title: "Sportlink authentication and transport"
description: Identity-provider requests, Navajo headers, club selection and bounded recovery.
---

This page is part of the [internal Sportlink API reference](/sync/sportlink-api/).
The current client is `lib/sportlink-api.js`; examples describe its behavior at
the reference revision. Use an account authorized for the club and data being
requested. The integration does not define Sportlink's full permission matrix.

## Hosts and configuration

| Setting | Default or purpose |
|---|---|
| Club web origin | `https://clubweb.sportlink.com` (`lib/sportlink-urls.js`) |
| `SPORTLINK_API_BASE` | `https://clubweb.sportlink.com/navajo/entity/common/clubweb` |
| `SPORTLINK_IDP` | `https://idm.sportlink.com` |
| `SPORTLINK_REALM` | `sportlink` |
| `SPORTLINK_CLIENT_ID` | `sportlink-club-web` |
| `SPORTLINK_REDIRECT_URI` | `https://clubweb.sportlink.com/` |
| `SPORTLINK_USERNAME`, `SPORTLINK_PASSWORD` | Account credentials |
| `SPORTLINK_OTP_SECRET` | Base32 TOTP secret when the login flow challenges for OTP |
| `SPORTLINK_TOKEN_CACHE` | `data/sportlink-tokens.json` under the working directory |

Changing `SPORTLINK_API_BASE` does not change browser navigation URLs. The browser
origin is the constant in `lib/sportlink-urls.js`.

## Identity-provider requests

The client uses the authorization-code flow with PKCE S256. It does not use a
password grant or a client secret. Paths in this section are relative to the
identity-provider host, not the Navajo API base.

### GET /realms/sportlink/protocol/openid-connect/auth

| Query parameter | Value sent by the client |
|---|---|
| `client_id` | Configured client ID |
| `redirect_uri` | Configured redirect URI |
| `response_type` | `code` |
| `response_mode` | `fragment` |
| `scope` | `openid` |
| `state`, `nonce` | New random values per login |
| `code_challenge` | Challenge derived from the per-login verifier |
| `code_challenge_method` | `S256` |

The initial request can return a redirect containing the code, or a login form.
The implementation maintains cookies during the identity-provider exchange,
reads the returned form action and submits URL-encoded `username`, `password`
and `locale=nl`. When an OTP form appears, it submits `otp`, `locale=nl` and the
form's `selectedCredentialId` when present. Form-action URLs are dynamic; do not
hardcode a captured action URL. The client extracts `code` from the redirect
fragment, including the password-only flow that does not present an OTP form.

### POST /realms/sportlink/protocol/openid-connect/token

Content type is `application/x-www-form-urlencoded` for both supported grants.

| Field | Authorization-code exchange | Refresh |
|---|---|---|
| `grant_type` | `authorization_code` | `refresh_token` |
| `client_id` | Configured client ID | Configured client ID |
| `code` | Code returned by login | Omitted |
| `redirect_uri` | Same configured redirect URI | Omitted |
| `code_verifier` | Original per-login verifier | Omitted |
| `refresh_token` | Omitted | Cached refresh token |

Consumed response fields are `access_token`, `refresh_token`, `expires_in` and
`refresh_expires_in`. A failed HTTP status or missing `access_token` fails the
exchange. Missing/falsy expiry values fall back to 3,600 seconds for access and
21,600 seconds for refresh. Expiry timestamps in the local cache are milliseconds
since the Unix epoch; token responses use lifetimes in seconds.

## Navajo request format

For example, the member-header read is:

```http
GET /navajo/entity/common/clubweb/member/MemberHeader?PublicPersonId=TEST001 HTTP/1.1
Host: clubweb.sportlink.com
Authorization: Bearer <access-token>
X-Navajo-Entity: member/MemberHeader
X-Navajo-Instance: KNVB
X-Navajo-Locale: nl
```

`X-Navajo-Entity` is the relative endpoint, including its namespace. The instance
is `Generic` for authorization discovery and club selection; normal club reads
use the resolved union, commonly `KNVB`. The direct Navajo client sets Bearer
authorization rather than forwarding the identity-provider cookie jar.

`call(endpoint, options)` serializes non-null query values with `String(value)`
and URL encoding. A supplied body is JSON with `Content-Type: application/json`.
The default method is GET without a body, POST with a body; `method` overrides
it. `union` overrides the per-call tenant. `timeoutMs` defaults to 90,000 for the
fetch operation. `callAll([{ endpoint, opts }])` preserves input result order
with eight workers by default; separate pools are not a global rate limiter.

## GET user/ClubAuthorizations

No endpoint-specific parameters are sent. The request uses `Generic` and returns
the `ClubAuthorizations` array. The client reads each row's `ClubId`, `UnionId`
and `IsSelected`.

```json
{
  "ClubAuthorizations": [
    { "ClubId": "example-club", "UnionId": "KNVB", "IsSelected": true }
  ]
}
```

Context resolution chooses the selected authorization, or the first row when
none is selected. An empty list fails with `user has no club authorizations`.
A constructor `union` remains an override. Concurrent calls on one client share
the pending context lookup.

## PUT user/SelectClub

This is a session-context mutation. Its JSON body is:

```json
{ "ClubId": "example-club", "UnionId": "KNVB" }
```

The tenant is `Generic`. The response must echo the expected `ClubId` and
`UnionId`; a mismatch fails recovery.

Automatic selection is attempted only for `NOT_AUTHORIZED_MISSING_CLUB`, with
no explicit per-call `union`, a compatible constructor union, and either one
authorization or exactly one selected authorization. Concurrent failures share
one pending repair. A selection version prevents late responses from causing
another repair for the same failure episode. A later loss of club context can
be repaired again even while the access token remains unchanged. Each original
request permits one club-recovery retry.

## Token cache and HTTP 401

The client reuses access tokens until the 30-second expiry margin. Calls on one
instance share pending renewal; processes sharing a token cache coordinate via
`<cacheFile>.lock` and re-read it after acquiring the lock. Refresh is tried when
its token remains usable. `invalid_grant` permits a fresh login; other refresh
failures propagate rather than triggering another login automatically.

After HTTP 401, the sent token is rejected and token acquisition runs once
before retrying. A delayed 401 for a token already replaced by another call can
reuse the new token. A second 401 fails. Club-selection recovery is a separate
bounded step; this is not an unlimited retry loop.

Cache writes use a PID-specific temporary file and atomic rename, requesting
mode `0600`. The lock helper creates directories with mode `0700`, waits at most
120 seconds and removes locks older than 180 seconds. Playwright has separate
storage-state and lock files; see [HTTP clients](/sync/direct-http-clients/).

## Response errors

JSON is parsed when possible; otherwise the response remains text. Non-success
HTTP statuses throw. A successful HTTP status with a JSON body containing
`Error: true` also throws unless the caller supplied `allowError: true`.
That option does not suppress HTTP-status errors.

| Evidence | Client behavior |
|---|---|
| HTTP 401 | One token recovery and retry, then throw |
| `NOT_AUTHORIZED_MISSING_CLUB` | One guarded club-context repair and retry |
| Search HTTP 420 with only violation `102` | Search wrapper refreshes its models once; see [search](/sync/sportlink-api/search/) |
| Other 4xx/5xx or Navajo error | Throw; no generic automatic retry in `SportlinkApi` |
| Invalid/missing endpoint data | Operation-specific validation rejects incomplete coverage |

Thrown Navajo errors carry `status`, `data` and `endpoint`; `Message` and
`ViolationCodes` are included when available. They are distinct from errors
wrapped for the user-facing club directory. Provider quotas and a generic
pagination/error catalogue are not established by this client.

Do not publish tokens, OTP secrets, cookies, signed photo URLs or authentication
URLs containing query/fragment credentials in examples or diagnostics. Mocked
coverage in
[`sportlink-api.test.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/sportlink-api.test.js)
includes parallel renewal, late 401 responses, repeated club-context loss and
bounded failure handling.
