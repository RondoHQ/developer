---
title: "Sportlink discipline API"
description: Date-filter discovery and the player discipline-case response consumed by Rondo Sync.
---

Part of the [internal Sportlink API reference](/sync/sportlink-api/).
These are selected-union GET requests with the common Navajo headers.

## GET competition/discipline/DisciplineFilters

No endpoint-specific parameters are sent. The direct wrapper requires nonempty
`DateFrom` and `DateTo` in the response. It obtains the date range from Sportlink
rather than calculating a hardcoded season window.

```json
{ "DateFrom": "2026-08-01", "DateTo": "2027-07-31" }
```

This is a synthetic illustration. The wrapper forwards the actual returned
values unchanged; the implementation does not establish inclusive/exclusive
range semantics or every date format accepted by the upstream service.

## GET competition/discipline/DisciplineClubCasesPlayer

| Query parameter | Source |
|---|---|
| `DateFrom` | `DisciplineFilters.DateFrom` |
| `DateTo` | `DisciplineFilters.DateTo` |

The required response collection is `Cases`, an array. A missing/non-array
collection is an error. Consumed fields are:

| Field | Local use |
|---|---|
| `DossierId` | Stable case identity |
| `PublicPersonId` | Member link when present |
| `MatchDate`, `MatchDescription`, `TeamName` | Match context |
| `ChargeCodes` | Array serialized to JSON, or retained scalar value |
| `ChargeDescription`, `SanctionDescription` | Charge and sanction descriptions |
| `ProcessingDate` | Source processing date |
| `AdministrativeFee` | Source fee retained for downstream processing |
| `IsCharged` | Exact true/false mapped to local 1/0; unknown values become null |
| `HomeTeam.PublicTeamId`, `AwayTeam.PublicTeamId` | Team identities |

Synthetic response subset:

```json
{
  "Cases": [
    {
      "DossierId": "EXAMPLE-CASE-001",
      "PublicPersonId": "TEST001",
      "MatchDate": "2026-09-05",
      "MatchDescription": "Example 1 - Visitors 1",
      "TeamName": "Example 1",
      "ChargeCodes": [],
      "ChargeDescription": "Example description",
      "SanctionDescription": null,
      "IsCharged": false,
      "HomeTeam": { "PublicTeamId": "example-team" },
      "AwayTeam": { "PublicTeamId": "visitor-team" }
    }
  ]
}
```

The integration reads the individual-player case service. It does not establish
endpoints for club/team cases, appeals, sanctions administration or writes.
The raw fee field has no currency/unit schema validated here; Rondo's
[Discipline pipeline](/sync/pipeline-discipline/) documents its downstream
interpretation.

## Snapshot boundaries

`fetchDisciplineCases()` reads filters first and validates `Cases` before
returning rows. The downloader upserts nonempty results in the local discipline
database; it does not clear that database on an empty response. Local case counts
can therefore differ from the current response length. Do not infer an upstream
delete operation from a case's absence in this date range.

The automatic-mode download can use its browser path after a direct failure;
`direct: true` propagates the direct failure. The browser navigates to the
discipline page and observes the individual-case response. Neither path proves
coverage outside Sportlink's returned date range.

Sources:
[`fetchDisciplineCases`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-operations.js),
[`download-discipline-cases.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/steps/download-discipline-cases.js),
[`discipline-db.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/discipline-db.js).
