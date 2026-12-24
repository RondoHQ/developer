---
title: "Sportlink club-directory API"
description: Club search parameters, exact club matching, official contacts and observed filter-model coverage.
---

Part of the [internal Sportlink API reference](/sync/sportlink-api/).
Production directory reads use the direct Sportlink client and selected union.
They do not require opening the browser address book to capture credentials.

## GET maintenance/addressbook/ClubSearchList

The directory adapter always supplies these query parameters:

| Parameter | Search by name | Search by city | Exact club lookup |
|---|---|---|---|
| `CityName` | Empty string | Search text | Empty string |
| `ClubName` | Search text | Empty string | Exact club identifier |
| `CommunityName` | Empty string | Empty string | Empty string |
| `DistrictId` | `-1` | `-1` | `-1` |
| `OrganizationId` | Empty string | Empty string | Exact club identifier |
| `ShowLiquidated` | String `false` | String `false` | String `false` |

The adapter accepts name/city query text of 2–80 trimmed characters. Those limits
are Rondo validation, not a discovered upstream maximum. An exact club ID must
match Rondo's `^[A-Z0-9]{7}$` allowlist.

The response contains `Items`, an array of club objects:

```json
{
  "Items": [
    {
      "ClubIdentifier": "TEST001",
      "ClubName": "Example Club",
      "RegionCode": "Oost",
      "StreetName": "Sportlaan",
      "AddressNumber": 2,
      "AddressNumberAppendix": "A",
      "ZipCode": "1234 AB",
      "City": "Teststad",
      "Telephone": null,
      "Email": "info@example.test"
    }
  ]
}
```

These are all club fields read by the adapter. `ClubIdentifier` and `ClubName`
must be usable; duplicate club IDs or malformed rows fail the response. Null
contact fields normalize to empty strings. The display address combines street,
number and appendix without inventing missing values.

The wrapper returns at most 100 normalized clubs plus `total`, `truncated` and
`fetched_at`. This is a local truncation rule, not an upstream pagination scheme.
Do not add an undocumented `limit` query parameter to emulate it.

## GET maintenance/addressbook/ClubOfficials

Before reading contacts, the directory adapter makes an exact `ClubSearchList`
lookup. It requires exactly one row with the requested identifier, then supplies:

| Query parameter | Value |
|---|---|
| `DistrictId` | `-1` |
| `FunctionId` | `-1` |
| `LastName` | Empty string |
| `OrganizationId` | Confirmed club identifier |
| `OrganizationName` | Confirmed identifier + ` - ` + confirmed club name |

The response again contains an `Items` array. Contact fields consumed are:

| Source field | Normalized field |
|---|---|
| `PersonId` | `id` |
| `FullName` | `name` |
| `FunctionDescription` | `function` |
| `Telephone` | `phone` |
| `Mobile` | `mobile` |
| `Email` | `email` |
| `RoleDescription` | `source` |
| `ClubName` | Used to validate the confirmed club |

Every contact must have a usable `PersonId`, `FullName`, a string
`FunctionDescription`, and an exact matching `ClubName`. Different function rows
for one person are retained. The wrapper does not collapse them into one role.

## Errors and wrapper behavior

An explicit `Items: []` is valid. Missing/non-array `Items`, malformed rows,
duplicate club codes or cross-club contacts are errors. An exact club lookup
with no result maps to local 404; multiple/wrong identities fail confirmation.

The Rondo adapter bounds concurrent directory operations with a busy guard
(local 429). It maps persistent upstream 401 to a session-expired message, other
upstream failures to an unavailable message, and returns sanitized local 502
errors without upstream headers, URLs or response bodies. Those are wrapper
statuses, not a complete list of statuses returned by Navajo.

The Rondo route authenticates with `X-Sync-API-Key`. That key is not forwarded as
Sportlink authentication. See the [Club Address Book feature](/features/club-directory/)
and [Sync Web Server API](/sync/web-api/) for the downstream interfaces.

## Observed-only SearchClubFilter

The legacy browser benchmark waits for the path
`maintenance/addressbook/SearchClubFilter` while navigating to
`/communication/address-book/clubs`, then copies a restricted set of request
headers for subsequent reads. Its code does not establish the request method,
query/body parameters or the filter response schema. This path is recorded for
coverage, not presented as a validated direct operation. Current production
directory reads do not depend on it.

Sources:
[`club-directory.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/club-directory.js),
[`club-directory.test.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/club-directory.test.js),
[`legacy benchmark`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/scripts/benchmark-sportlink.js).
