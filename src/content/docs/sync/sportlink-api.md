---
title: "Internal Sportlink API reference"
description: Endpoint inventory, authentication, request parameters and response fields used by Rondo Sync.
---

Sportlink Club's web interface uses a JSON API under
`https://clubweb.sportlink.com/navajo/entity/common/clubweb`. This reference covers
every Sportlink endpoint identified in Rondo Sync's implementation at
[`920987028522746cf4f5434adfc6596b7368a054`](https://github.com/RondoHQ/rondo-sync/tree/920987028522746cf4f5434adfc6596b7368a054),
reviewed on 24 December 2026: 26 paths called by production code and one additional
path observed by a legacy browser benchmark. Identity-provider endpoints are
documented separately under authentication.

This is an implementation-derived reference, not a Sportlink-published API
contract. It is complete for those known paths, not an inventory of every service
Sportlink operates. Response tables describe the fields Rondo reads; they do not
claim that upstream responses contain only those fields. Examples use synthetic
identities and illustrate response subsets. No authenticated upstream requests,
imports or writes were performed to prepare this reference.

## Reference sections

| Section | Contents |
|---|---|
| [Authentication and transport](/sync/sportlink-api/authentication/) | OpenID Connect login, token renewal, headers, club context, errors and retry limits |
| [Member search](/sync/sportlink-api/search/) | Filter models, active/inactive search, bond-team selection and the complete tracked field catalogue |
| [Member details](/sync/sportlink-api/members/) | Personal data, communication, addresses, parents, functions, committees, free fields, invoices and header metadata |
| [Teams and membership history](/sync/sportlink-api/teams/) | Club/union teams, players, staff and historical member-team relations |
| [Discipline](/sync/sportlink-api/discipline/) | Default date filters and individual player cases |
| [Club directory](/sync/sportlink-api/club-directory/) | Club search, exact identity checks and official contact details |
| [Browser writes and photos](/sync/sportlink-api/writes-and-photos/) | Observed parent PUT, browser-mediated updates and signed photo downloads |

For transport selection inside pipelines, see [HTTP clients](/sync/direct-http-clients/).
The [Sync Web Server API](/sync/web-api/) is a separate Rondo service; its API key
does not authenticate Sportlink requests.

## Endpoint inventory

Paths below are relative to the Navajo base URL. GET parameters go in the query
string; POST/PUT parameters described as a body are JSON. Member reads use
`PublicPersonId`; team rosters use `PublicTeamId`. Treat identifiers as opaque
strings rather than deriving them from names or local WordPress IDs.

| Method | Path | Reference |
|---|---|---|
| GET | `user/ClubAuthorizations` | [Authentication](/sync/sportlink-api/authentication/) |
| PUT | `user/SelectClub` | [Authentication](/sync/sportlink-api/authentication/) |
| GET | `member/search/FilterMembersSimple` | [Search](/sync/sportlink-api/search/) |
| GET | `member/search/FilterMembersExtended` | [Search](/sync/sportlink-api/search/) |
| POST | `member/search/SearchMembers` | [Search](/sync/sportlink-api/search/) |
| GET | `member/persondata/MemberPersonData` | [Members](/sync/sportlink-api/members/) |
| GET | `member/persondata/MemberCommunication` | [Members](/sync/sportlink-api/members/) |
| GET | `member/persondata/MemberAddresses` | [Members](/sync/sportlink-api/members/) |
| GET | `member/MemberParentalInfo` | [Members](/sync/sportlink-api/members/) |
| GET | `member/MemberHeader` | [Members](/sync/sportlink-api/members/) |
| GET | `member/function/MemberFunctions` | [Members](/sync/sportlink-api/members/) |
| GET | `member/function/MemberCommittees` | [Members](/sync/sportlink-api/members/) |
| GET | `member/remarks/MemberFreeFields` | [Members](/sync/sportlink-api/members/) |
| GET | `member/financial/MemberPaymentInvoiceAddress` | [Members](/sync/sportlink-api/members/) |
| GET | `member/financial/MemberPaymentInvoiceInformation` | [Members](/sync/sportlink-api/members/) |
| GET | `member/team/MemberTeams` | [Teams](/sync/sportlink-api/teams/) |
| GET | `team/UnionTeams` | [Teams](/sync/sportlink-api/teams/) |
| GET | `team/ClubTeams` | [Teams](/sync/sportlink-api/teams/) |
| GET | `team/teamperson/UnionTeamPlayers` | [Teams](/sync/sportlink-api/teams/) |
| GET | `team/teamperson/UnionTeamNonPlayers` | [Teams](/sync/sportlink-api/teams/) |
| GET | `team/teamperson/ClubTeamPlayers` | [Teams](/sync/sportlink-api/teams/) |
| GET | `team/teamperson/ClubTeamNonPlayers` | [Teams](/sync/sportlink-api/teams/) |
| GET | `competition/discipline/DisciplineFilters` | [Discipline](/sync/sportlink-api/discipline/) |
| GET | `competition/discipline/DisciplineClubCasesPlayer` | [Discipline](/sync/sportlink-api/discipline/) |
| GET | `maintenance/addressbook/ClubSearchList` | [Club directory](/sync/sportlink-api/club-directory/) |
| GET | `maintenance/addressbook/ClubOfficials` | [Club directory](/sync/sportlink-api/club-directory/) |

The browser parent writer also observes **PUT `member/MemberParentalInfo`**;
its direct request-body contract is not established. The legacy benchmark waits
for `maintenance/addressbook/SearchClubFilter`, but does not define its method,
parameters or response schema. Both limitations are documented in the relevant
sections. Test-only paths `team/Players` and `team/NonPlayers` are mock routes,
not evidence of additional upstream endpoints.

## Coverage and maintenance

Known gaps are the full upstream endpoint catalogue, complete response schemas,
Sportlink permission/role matrices, provider quotas, generic pagination contracts,
write payloads other than club selection, and the address-book filter model.
Do not infer a supported CRUD operation from a GET route or a browser field name.

When extending the integration, record the exact method, relative path, tenant,
query/body parameters, consumed response fields and failure behavior. Add a
synthetic fixture and link its source revision here. Missing arrays, omitted
fields, explicit `null` values and empty lists represent different evidence;
retain that distinction before applying changes downstream.

The inventory comes from
[`sportlink-api.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-api.js),
[`sportlink-operations.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-operations.js),
the member readers, club-directory adapter, browser writers and their tests at
the pinned revision. These tests establish client behavior, not current live
availability or a provider guarantee.
