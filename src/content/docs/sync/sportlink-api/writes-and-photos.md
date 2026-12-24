---
title: "Sportlink browser writes and photos"
description: Confirmed write observations, browser update boundaries and signed photo-byte reads.
---

Part of the [internal Sportlink API reference](/sync/sportlink-api/).
Most documented Navajo operations are reads. The direct client also performs
the [club-selection PUT](/sync/sportlink-api/authentication/#put-userselectclub).
Member updates in Rondo Sync use browser automation. A read endpoint or editable
form does not establish a direct write payload.

## Observed PUT member/MemberParentalInfo

The parent writer navigates to
`/member/member-details/<PublicPersonId>/general`, captures the GET parent data,
selects one unambiguous numbered slot and edits the appropriate form inputs:

| Slot | Form fields |
|---|---|
| Parent 1 | `NameParent1`, `EmailAddressParent1`, `TelephoneParent1` |
| Parent 2 | `NameParent2`, `EmailAddressParent2`, `TelephoneParent2` |

When saving, it explicitly waits for a successful **PUT** whose URL contains
`/navajo/entity/common/clubweb/member/MemberParentalInfo`. It then re-reads the
parent GET and verifies the intended slot values. The code establishes this
method/path observation, but does not construct or retain a direct PUT body or
its full query/header contract. A handcrafted partial JSON body would be an
unverified addition, so no direct request example is supplied.

Existing-slot email changes require explicit audited old/new addresses and a
compatible parent name. Email-only writes preserve the slot's name and phone.
Contact replacements validate all target values, and ambiguous slots stop
before saving. See [parent-slot reverse sync](/sync/reverse-sync/) for queue and
audit rules. Reading source data for this reference does not execute those jobs.

## Other member updates through the browser

`lib/reverse-sync-sportlink.js` maps canonical Rondo fields to these UI controls:

| UI section | Source controls used |
|---|---|
| General communication | `Email1`/legacy `Email`, `Email2`, `Mobile1`/legacy `Mobile`, `Mobile2`, `Telephone1`/legacy `Phone` |
| General address | `StreetName`, `AddressNumber`, `AddressNumberAppendix`, `ZipCode`, `City`, `CountryCode` |
| Other/free fields | `Remarks3`, `inputRemarks8`/`Remarks8` |
| Financial | `HasFinancialTransferBlockOwnClub` |

These are **form controls**, not JSON request schemas. The implementation opens
the correct section, enters edit mode, fills changed controls and saves through
Sportlink's UI. It has post-save field verification, although the generic writer
can log an unverified result if it cannot re-enter edit mode. Do not equate that
path with a validated direct HTTP write contract.

Member creation/deletion, function/committee writes, team changes, discipline
writes and invoice/payment mutations have no direct contracts established in
the reviewed integration. They remain outside the verified endpoint catalogue.

## Photo metadata and bytes

**GET `member/MemberHeader?PublicPersonId=TEST001`** returns `Photo.Url` and
`Photo.PhotoDate` when available. `Photo.Url` points to a separate HTTPS binary
resource, potentially on a CDN with a signed URL. It is not a new Navajo path
under `/member/`, and its host/query must not be reconstructed from a person ID.

The operation helper `fetchPhoto(api, personId)`:

1. Obtains the exact member's header and returns `sha256: 'none'` with no bytes
   if there is no photo URL.
2. Requires an HTTPS URL, downloads it with a 30-second timeout, and requires a
   successful HTTP response.
3. Accepts JPEG, PNG, GIF or WebP content types and rejects empty files or files
   above the default 10 MiB limit.
4. Returns downloaded bytes, a SHA-256 content fingerprint and the source photo
   date. The fingerprint is computed locally, not supplied by `MemberHeader`.

No Sportlink Bearer token is attached by that separate byte fetch. The URL is
used as returned by the authenticated header request. Do not copy signed URLs
or real member images into public documentation.

There are multiple download paths. The older `photo-utils.js` helper used by
photo processing has a 10-second fetch timeout, rejects files below 100 bytes
and records a literal `404 Not Found` as permanently unavailable. Its checks
are not identical to the stricter `fetchPhoto` helper; do not assume one
universal photo-download policy. The pipeline is documented under
[People photos](/sync/pipeline-people/).

## Browser photo upload

`SportlinkPhotoUpload` first navigates to the exact member's general page,
requires a successful GET `MemberHeader` response matching its `PublicPersonId`,
and checks the visible relation code. It reads the current binary fingerprint
before comparing it with the expected photo.

Upload uses the existing controls `#photoUploadDetailPageHeader`,
`#btnFileUploadAdd` or `#inputChooseFileHidden`, and `#btnUploadFile`, with a JPEG
file supplied through Playwright. An unknown crop/error screen stops the flow.
The implementation does not establish the underlying upload HTTP path or
multipart schema; do not infer one from these selectors. The surrounding
[photo reverse-sync workflow](/sync/reverse-sync/) owns job verification and
uncertain upload outcomes.

Sources:
[`parent-slot-sync.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/parent-slot-sync.js),
[`reverse-sync-sportlink.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/reverse-sync-sportlink.js),
[`photo operations`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-operations.js),
[`sportlink-photo-upload.js`](https://github.com/RondoHQ/rondo-sync/blob/920987028522746cf4f5434adfc6596b7368a054/lib/sportlink-photo-upload.js).
