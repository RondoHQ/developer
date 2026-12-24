---
title: "Sportlink teams and membership history"
description: Union and club team lists, player/staff rosters, stable identities and historical memberships.
---

Part of the [internal Sportlink API reference](/sync/sportlink-api/).
All endpoints use GET in the direct client, with the selected club's union.

## Team lists

| Path | Parameters sent | Required response collection |
|---|---|---|
| `team/UnionTeams` | None | `Team` array |
| `team/ClubTeams` | None | `Team` array |

The team downloader consumes these row fields:

| Field | Interpretation in Rondo Sync |
|---|---|
| `PublicTeamId` | Stable Sportlink team ID |
| `TeamName`, falling back to `Name` | Display name |
| `TeamCode` | Display/matching code, not a globally unique identity |
| `GameActivityDescription` | Game activity description |
| `Gender` | Source gender value |
| `HasUnionTeamConnection` | Club-team rows with a truthy value are excluded to avoid reimporting a union-linked team |

```json
{
  "Team": [
    {
      "PublicTeamId": "example-team",
      "TeamName": "Example 1",
      "TeamCode": "1",
      "GameActivityDescription": "Veld - Algemeen",
      "Gender": "Male"
    }
  ]
}
```

Missing/non-array `Team` fails `fetchTeamLists()`. The downloader rejects a
snapshot if any included row lacks both a usable name and ID. Identical names
or codes can refer to distinct Saturday/Sunday teams; retain `PublicTeamId`
through all joins. Empty arrays are explicit empty lists, not evidence that an
earlier request failed.

## Team rosters

Each endpoint sends query parameter `PublicTeamId` and requires a `Person` array.

| Path | Team kind | Role field consumed |
|---|---|---|
| `team/teamperson/UnionTeamPlayers` | Union | `RoleFunctionDescription` |
| `team/teamperson/UnionTeamNonPlayers` | Union | `FunctionDescription` |
| `team/teamperson/ClubTeamPlayers` | Club | `RoleFunctionDescription` |
| `team/teamperson/ClubTeamNonPlayers` | Club | `FunctionDescription` |

```json
{
  "Person": [
    { "PublicPersonId": "TEST001", "RoleFunctionDescription": "Teamspeler" }
  ]
}
```

Both player and staff rows use `PublicPersonId`. The downloader skips rows
without an ID or the corresponding role field, while its raw player/staff
counts still count the returned rows. Do not equate that count with the number
of locally mapped memberships.

`fetchTeamRoster(api, teamId, { isUnion })` fetches players and staff together.
The downloader processes teams sequentially and replaces the roster cache only
after the required reads succeed. `rosters: false` validates team lists without
writing the roster cache. These are local JavaScript options, not query flags
on the upstream endpoints.

## Member team history

**GET `member/team/MemberTeams`** sends:

| Query parameter | Value |
|---|---|
| `PublicPersonId` | Exact member relation code |
| `ShowInactive` | `true` (serialized as the string `true`) |

Its response uses a `Team` array. The implementation and fixtures read the
following fields when interpreting history; not every row is guaranteed to
contain each field:

| Field | Use |
|---|---|
| `PublicTeamId` | Preferred stable team identity |
| `TeamName` | Display name and constrained fallback matching |
| `RoleFunctionDescription`, `FunctionDescription`, `RoleDescription` | Role descriptions used by history normalization |
| `RelationStart`, `RelationEnd` | Source membership dates |
| `Status` | Explicit `ACTIVE`/`INACTIVE` evidence |
| `SeasonDescription` | Season context for interpreting an absent end date |
| `GameTypeDescription` | Context seen in fixtures; it cannot resolve an ambiguous same-name team by itself |

```json
{
  "Team": [
    {
      "PublicTeamId": "example-team",
      "TeamName": "Example 1",
      "RoleFunctionDescription": "Teamspeler",
      "RelationStart": "2025-08-01",
      "RelationEnd": "2026-06-30",
      "Status": "INACTIVE",
      "SeasonDescription": "2025/2026"
    }
  ]
}
```

The quick roster responses do not supply the membership start/end dates needed
for history. The Teams pipeline therefore follows its quick work-history pass
with the detailed member-history reader.

`ShowInactive=true` requests historical rows; it does not make an empty end date
proof of a current membership. Rondo's season normalizer can infer June 30 for a
recognized closed season with a consistent start date and no explicit `ACTIVE`
status. That is a **local inference**, not a date returned by the API. Explicit
end dates, active continuing copies, unknown seasons and contradictory periods
remain authoritative or unresolved. Repeated seasonal copies are reconciled
before writing downstream history.

## Browser and failure behavior

The strict member-history reader requires an explicit `Team` array. On the
browser path it waits for the memberships panel and enables its inactive
checkboxes. A panel that fails to render can trigger one navigation retry;
its absence never proves an empty membership history. A confirmed missing
person raises `ERR_SPORTLINK_MEMBER_NOT_FOUND` instead of silently returning no
teams. Targeted onboarding can use its bounded
[source-read recovery](/features/onboarding/#sportlink-source-read-recovery).

Sources:
[`team operations`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-operations.js),
[`team downloader`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/steps/download-teams-from-sportlink.js),
[`season normalization`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/team-membership-periods.js),
[`member-team tests`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/member-team-fetch.test.js),
[`team-identity tests`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/team-identity.test.js).
