---
title: "Sportlink member search"
description: Search filter models, request construction, inactive members and the tracked source-field catalogue.
---

Part of the [internal Sportlink API reference](/sync/sportlink-api/).
All three paths use the selected club's union and the common
[Navajo headers](/sync/sportlink-api/authentication/#navajo-request-format).

## Filter model endpoints

| Method | Path | Parameters | Result used by the client |
|---|---|---|---|
| GET | `member/search/FilterMembersSimple` | None sent | Full simple filter model, stored as `InputSimple` |
| GET | `member/search/FilterMembersExtended` | None sent | Full extended filter model, stored as `InputExtended` |

The filter models are returned by Sportlink and cached on `SearchMembersClient`.
Preserve their full structure when constructing a search. The integration does
not have a complete static schema or a permanent enum catalogue for these models.

The wrapper modifies these known locations on a deep copy:

| Model location | Behavior |
|---|---|
| `InputSimple.SearchValue.Options[]` where `Name === 'SEARCHVALUE'` | Set `Value` to `searchText`, or `null` for an unfiltered search |
| `InputSimple.MemberStatus.Options[]` | For `includeInactive: true`, select only the row with `Id === 'INACTIVE'`; otherwise deselect that row and preserve the model's other selections |
| `FetchUnionTeams.Options[]` in either model where `Name === 'FETCHUNIONTEAMS'` | For `includeUnionTeams: true`, set `Value` to the string `'true'` |

Despite its name, `includeInactive: true` means **inactive-only** in this wrapper,
not active plus inactive. An active search is a separate request. If the bond-team
option is unavailable, an opted-in search throws `SearchModelError` rather than
silently returning records without that column.

## POST member/search/SearchMembers

There are no query parameters in the implemented call. The JSON body wraps both
complete models:

```js
const simple = await api.call('member/search/FilterMembersSimple');
const extended = await api.call('member/search/FilterMembersExtended');
const body = { Filters: { InputSimple: simple, InputExtended: extended } };
// Apply the supported option changes to a copy before submitting.
const response = await api.call('member/search/SearchMembers', { body });
```

This example shows the envelope. Prefer the existing wrapper, which also handles
option changes and model invalidation:

```js
const { SportlinkApi } = require('./lib/sportlink-api');
const { SearchMembersClient } = require('./lib/sportlink-operations');

const api = new SportlinkApi();
try {
  const search = new SearchMembersClient(api);
  const rows = await search.search({
    searchText: 'TEST001',
    includeInactive: false,
    includeUnionTeams: true,
  });
  const exact = rows.filter(row => row.PublicPersonId === 'TEST001');
  // Require one exact identity before using this as an individual source read.
} finally {
  await api.close();
}
```

These are illustrative integration snippets, not instructions to run a local
sync. Keep authenticated work in the authorized server context.

The response contains a `Members` array, for example this synthetic subset:

```json
{
  "Members": [
    {
      "PublicPersonId": "TEST001",
      "FirstName": "Test",
      "Infix": null,
      "LastName": "Member",
      "Email": "member@example.test",
      "EmailAlternative": null,
      "DateOfBirth": "2000-01-15",
      "KernelGameActivities": "Veld - Algemeen",
      "AgeClassDescription": "Senioren",
      "UnionTeams": "Example 1"
    }
  ]
}
```

`Members: []` is an explicit empty result. A missing/non-array `Members` fails
the wrapper. Search text is not an identity guarantee: the targeted reader
requires one exact `PublicPersonId`, retries an absent active match with the
inactive selector, and rejects duplicate matches. It also checks the presence
and scalar/null shape of `KernelGameActivities` and `AgeClassDescription`.

The bulk People reader validates IDs, deduplicates results and stores its own
`ObservedAt` and `SourceComplete` metadata. Those names are **local snapshot
metadata**, not documented `SearchMembers` response fields. No generic upstream
pagination contract is established here; the browser path's alphabet search
and expansion controls are not a `page`/`limit` HTTP contract.

## Search-definition recovery

When a search throws HTTP 420 and its nonempty `ViolationCodes` array contains
only code `102` (numeric or string), the wrapper refetches both models, reapplies
the options and submits once more. Other errors and mixed violation codes are
not treated as stale models. A second failure propagates.

## Tracked source-field catalogue

The following is the complete name catalogue in `config/sportlink-fields.json`
at the reference revision. It records fields the tooling knows about, not a
guarantee that every search selection returns every field. This catalogue does
not provide an upstream required-field list or authoritative types for unused
fields. Preserve omitted values separately from explicit empty strings/nulls.

| Group | Exact source field names |
|---|---|
| Identity and names | `PublicPersonId`, `ImportedPersonId`, `FirstName`, `Infix`, `Initials`, `LastName`, `FullName`, `NickName` |
| Demographics | `Age`, `AgeClassDescription`, `GenderCode`, `DateOfBirth`, `DateOfPassing`, `PlaceOfBirth`, `NationalityDescription` |
| Membership and dates | `MemberSince`, `MemberStatus`, `MemberStatusDescription`, `TypeOfMember`, `TypeOfMemberDescription`, `RelationStart`, `RelationEnd`, `LastUpdate` |
| Activities and teams | `KernelGameActivities`, `ClubGameActivities`, `UnionTeams`, `ClubTeams` |
| Member communication | `Email`, `EmailAlternative`, `Mobile`, `MobileAlternative`, `Telephone`, `TelephoneAlternative`, `ContactThroughParents` |
| Parent 1 | `NameParent1`, `TelephoneParent1`, `EmailAddressParent1` |
| Parent 2 | `NameParent2`, `TelephoneParent2`, `EmailAddressParent2` |
| Address | `StreetName`, `AddressNumber`, `AddressNumberAppendix`, `ZipCode`, `City`, `CountryCode`, `CountryName` |
| Identification | `TypeOfIdentification`, `TypeOfIdentificationDescription`, `IdentificationNumber`, `IdentificationExpirationDate` |
| Photo and display | `PersonImageDate`, `PrivacyLevelDescription`, `Tooltip` |
| Remarks | `Remarks`, `Remarks1`, `Remarks2`, `Remarks3`, `Remarks4`, `Remarks5`, `Remarks6`, `Remarks7`, `Remarks8`, `Remarks9`, `Remarks10`, `Remarks21`, `Remarks22`, `Remarks23`, `Remarks24`, `Remarks25`, `Remarks26` |

The partial `/general` member-detail response does not supply all bulk-search
fields. In particular, do not erase activity or age category because a general
read omitted them. See [member-detail mapping](/sync/sportlink-api/members/).

Sources:
[`SearchMembersClient`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-operations.js),
[`field catalogue`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/config/sportlink-fields.json),
[`member-search.test.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/test/member-search.test.js).
