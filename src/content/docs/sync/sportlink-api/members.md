---
title: "Sportlink member details"
description: Personal data, contact details, parents, functions, free fields, invoices and header metadata.
---

Part of the [internal Sportlink API reference](/sync/sportlink-api/).
Every GET on this page sends query parameter `PublicPersonId`, the member's
Sportlink relation code, and uses the selected union with the common Navajo
headers. Response fields below are the subset consumed by the integration.

## General member data

| Method and path | Consumed response container | Fields read |
|---|---|---|
| GET `member/persondata/MemberPersonData` | `Person` | `PublicPersonId`, `FirstName`, `Infix`, `LastName`, `GenderCode`, `DateOfBirth`, `MemberSince`, `DateOfPassing`, `TypeOfMemberDescription` |
| GET `member/persondata/MemberCommunication` | `Communication` | `Email1`, `Email2`, `Mobile1`, `Mobile2`, `Telephone1`, `Telephone2` |
| GET `member/persondata/MemberAddresses` | `Address` | `StreetName`, `AddressNumber`, `AddressNumberAppendix`, `ZipCode`, `City`, `CountryCode`, `CountryName` |
| GET `member/MemberParentalInfo` | Top-level fields | `NameParent1`, `TelephoneParent1`, `EmailAddressParent1`, `NameParent2`, `TelephoneParent2`, `EmailAddressParent2` |

`Address` can be an object or an array; `buildGeneralMember()` uses the first row
when it is an array. This does not establish a general primary-address selection
rule for Sportlink. Parent slots remain numbered source slots, not two inferred
WordPress relationships.

Synthetic response subsets for the first two endpoints:

```json
{
  "Person": {
    "PublicPersonId": "TEST001",
    "FirstName": "Test",
    "Infix": null,
    "LastName": "Member",
    "DateOfBirth": "2000-01-15",
    "MemberSince": "2020-08-01"
  }
}
```

```json
{
  "Communication": {
    "Email1": "member@example.test",
    "Email2": null,
    "Mobile1": null,
    "Mobile2": null,
    "Telephone1": null,
    "Telephone2": null
  }
}
```

The general reader flattens `Communication.Email1` into `Email`, while the
second address remains `Email2`. Similarly `Mobile1` becomes `Mobile`, and
`Telephone1` becomes `Telephone`. Do not assume these detail-field names match
bulk search's `EmailAlternative`, `MobileAlternative` or `TelephoneAlternative`.

With `strict: true`, general reads require:

- `Person.PublicPersonId` exactly matches the requested ID, and `FirstName`,
  `LastName`, `DateOfBirth` are present.
- `Communication` explicitly contains both `Email1` and `Email2`.
- The address response explicitly contains `Address`.
- Parent data explicitly contains both `EmailAddressParent1` and
  `EmailAddressParent2`.

Presence may still mean an empty/null value. A failed request or an omitted
property cannot prove that a saved downstream value should be cleared. General
details omit bulk fields such as `KernelGameActivities` and `AgeClassDescription`;
the individual refresh combines a fresh exact-ID search with the partial detail
response rather than treating it as a complete member replacement.

## Functions and committees

| Method and path | Direct response array | Fields consumed per row |
|---|---|---|
| GET `member/function/MemberFunctions` | `Function` | `FunctionDescription`, `RelationStart`, `RelationEnd`, `Status` |
| GET `member/function/MemberCommittees` | `Committee` | `PublicCommitteeId` or `CommitteeId`, `CommitteeName`, `CommitteeFunctionName` or `FunctionDescription`, `RelationStart`, `RelationEnd`, `Status` |

```json
{
  "Function": [
    {
      "FunctionDescription": "Trainer",
      "RelationStart": "2026-08-01",
      "RelationEnd": null,
      "Status": "ACTIVE"
    }
  ]
}
```

The direct reader requires both arrays, including explicit `[]` for no results.
It wraps them locally as `MemberFunctions` and `MemberCommittees` and marks
`snapshot_complete` per component. Those wrappers are Rondo's combined return
format, not two additional upstream endpoints. The legacy parser also tolerates
single rows, but that tolerance is not a complete-snapshot guarantee.

The parser recognizes `ACTIVE` and `Actief`, or an absent relation end, when
deriving activity. Strict browser source checks additionally require function
descriptions and committee name/role coverage. Failed/incomplete snapshots must
not erase previously stored memberships. Member team history has a separate
[endpoint and date interpretation](/sync/sportlink-api/teams/#member-team-history).

## Free fields

**GET `member/remarks/MemberFreeFields`** returns `FreeFields`, with entries
`Remarks1` through `Remarks8` read by the parser. Each is an object containing
`Value`, not a top-level string:

```json
{
  "FreeFields": {
    "Remarks3": { "Value": "12345" },
    "Remarks8": { "Value": "15-09-2026" }
  }
}
```

Values are trimmed and empty values become null. The legacy mappings parse
`Remarks3.Value` as the FreeScout ID and `Remarks8.Value` as the VOG date. ISO
`YYYY-MM-DD` dates remain unchanged; `DD-MM-YYYY` is converted to ISO, and unknown
formats are retained rather than guessed. Other remarks are exposed as
`remark1` through `remark8`. Configurable downstream free-field mappings are
described in the [Functions pipeline](/sync/pipeline-functions/).

The direct other-tab reader requires `FreeFields` and the explicit presence of
`FreeFields.Remarks8.Value`, even when empty, before accepting VOG coverage. It
also reads `MemberHeader` for photo and financial-block metadata.

## Financial invoice details

| Method and path | Container | Fields read |
|---|---|---|
| GET `member/financial/MemberPaymentInvoiceAddress` | `Address` object | `StreetName`, `AddressNumber`, `AddressNumberAppendix`, `ZipCode`, `City`, `CountryName`, `IsDefault` |
| GET `member/financial/MemberPaymentInvoiceInformation` | `PaymentInvoiceInformation` | `LastName`, `Infix`, `Initials`, `EmailAddress`, `ExternalInvoiceCode` |

Synthetic contact response:

```json
{
  "PaymentInvoiceInformation": {
    "LastName": "Example",
    "Infix": null,
    "Initials": "T.",
    "EmailAddress": "billing@example.test",
    "ExternalInvoiceCode": "EXAMPLE-001"
  }
}
```

These endpoints provide the member's invoice address/contact configuration,
not a transaction ledger or a list of paid invoices. The address parser converts
the house number to a string and maps `IsDefault === true` to local integer `1`;
other values become `0`. Empty contact values map to null. The financial reader's
existing tolerance of absent containers is weaker than strict onboarding source
coverage and should not be promoted into an upstream schema guarantee.

## Header, financial block and photo metadata

**GET `member/MemberHeader`** exposes the following fields used by Rondo:

| Field | Use |
|---|---|
| `HasFinancialTransferBlockOwnClub` | Exact boolean `true` becomes local `has_financial_block: 1`; other values become `0` |
| `Photo.Url` | URL for a separate photo-byte download |
| `Photo.PhotoDate` | Photo source timestamp retained as metadata |

```json
{
  "HasFinancialTransferBlockOwnClub": false,
  "Photo": { "Url": null, "PhotoDate": null }
}
```

A missing photo URL is normally treated as no downloadable photo. The reverse
photo adapter rejects the contradictory case of a date without a URL. See
[photos](/sync/sportlink-api/writes-and-photos/) for download validation and
browser upload boundaries.

## Combined reads and evidence

`fetchMemberBundle(api, personId)` requests these ten member endpoints plus
`member/team/MemberTeams` in parallel through `callAll()`. Its local keys are
`personData`, `communication`, `addresses`, `parentalInfo`, `memberHeader`,
`freeFields`, `functions`, `committees`, `teams`, `invoiceAddress` and
`invoiceInformation`. They are not a new Sportlink bulk endpoint. A bundle does
not replace each consumer's identity, completeness and null/absence checks.

Sources:
[`member readers and parsers`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/steps/download-functions-from-sportlink.js),
[`photo-utils.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/photo-utils.js),
[`source-retry tests`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/sportlink-source-retry.test.js),
[`individual-source tests`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/sync-individual-member-source.test.js).
