---
title: "People Pipeline"
---

Syncs member data from Sportlink Club to Laposta email marketing lists and Rondo Club, including photos.

## Name fields

Sportlink members keep `FirstName`, `Infix` and `LastName` in Rondo's
`first_name`, `infix` and `last_name`. An empty source infix is sent explicitly
so an old value can be cleared. Regular Laposta member lists retain their
separate `tussenvoegsel` field.

## Schedule

Runs **4x daily** at 8:00, 11:00, 14:00, and 17:00 (Amsterdam time).

```bash
scripts/sync.sh people          # Production (with locking + email report)
node pipelines/sync-people.js --verbose   # Direct execution (verbose)
```

## Pipeline Flow

```
pipelines/sync-people.js
├── Step 1: steps/download-data-from-sportlink.js    → data/laposta-sync.sqlite, data/rondo-sync.sqlite
├── Step 1b: steps/download-inactive-members.js      → deceased-member safety input
├── Step 2: steps/prepare-laposta-members.js         → data/laposta-sync.sqlite (members table)
├── Step 3: steps/submit-laposta-list.js             → Laposta API
│   └── steps/sync-stale-laposta-identities.js       → stale identities + inherited parent birthdays
├── Step 3a: steps/sync-former-members-to-laposta.js  → former-member unsubscribes
├── Step 3b: steps/sync-deceased-members.js          → deceased-member unsubscribes
├── Step 4: steps/submit-rondo-club-sync.js          → Rondo Club API (members + parents + birthdate)
├── Step 4b: steps/sync-deceased-members.js          → Rondo Club death dates
├── Step 5: steps/download-photos-from-api.js        → photos/ directory
└── Step 6: steps/upload-photos-to-rondo-club.js     → Rondo Club API (media)
```

## Step-by-Step Details

### Step 1: Download from Sportlink

**Script:** `steps/download-data-from-sportlink.js`
**Function:** `runDownload({ logger, verbose })`

1. Uses `SportlinkApi` for direct Keycloak/PKCE/TOTP authentication
2. Builds `SearchMembers` filters from the current simple and extended models, explicitly enabling the bond-team column (`includeUnionTeams: true`)
3. Validates member IDs, deduplicates the result and marks the source complete
4. Stores raw JSON with `SourceComplete` and `ObservedAt` in `data/laposta-sync.sqlite` → `sportlink_runs`

The step falls back to its browser path on direct failure in automatic mode,
reusing the pipeline's shared `SportlinkSession`. The pipeline retains ownership
of closing it. Onboarding acquires a page from that session only after its source
inventory returns checks to perform; an empty inventory does not start Chromium.
Later preparation/submission steps update `rondo_club_members`; photo metadata
is refreshed through `MemberHeader` during photo processing. See [HTTP clients](/sync/direct-http-clients/).

**Output:** `{ success, memberCount }`

**Databases written across download and subsequent processing:**
- `data/laposta-sync.sqlite`: `sportlink_runs` (full JSON dump)
- `data/rondo-sync.sqlite`: `rondo_club_members` (per-member data with `source_hash`)

The People pipeline also uses the shared direct API client for an inactive-member search. This is intentionally
separate from the active-member import: former members are not re-imported, but their
`DateOfPassing` remains visible for death-date reconciliation.

### Step 2: Prepare Laposta Members

**Script:** `steps/prepare-laposta-members.js`
**Function:** `runPrepare({ logger, verbose })`

1. Reads latest Sportlink results from `data/laposta-sync.sqlite` → `sportlink_runs`
2. Applies field mappings from `config/field-mapping.json` to transform Sportlink fields to Laposta custom fields
3. Reads the current-season obligation units from `GET /rondo/v1/volunteer-obligations`
4. Maps each Rondo person ID to its tracked KNVB ID or standalone-parent email and adds the three numeric volunteer counters
5. Reads the live members of each configured Laposta list before allocating separate member and parent identities
6. Allocates member entries first, then deduplicated parents, preserving matching parent placements and occupied legacy slots
7. Stops preparation before database writes if the four lists cannot accommodate every entry
8. Computes `source_hash` for each member (SHA-256 of email + custom fields) and upserts into `data/laposta-sync.sqlite` → `members` table

**Output:** `{ success, lists: [{ total }], excluded }`

**Key transformations** (configured in `config/field-mapping.json`):
- `GenderCode`: "Male" → "M", "Female" → "V"
- `UnionTeams`: comma-separated team list
- Parent entries: creates person entries with `oudervan` (child names) field
- `vrijwilligersplicht`: total required duties across active obligations (`required_count`), independent of completed or planned shifts; `-1` when all obligations are exempt or not applicable
- `vrijwilligersingepland`: current-season planned duties (`pending_count`)
- `vrijwilligersafgerond`: current-season completed/credited duties (`completed_count`), including Rondo's qualifying cancellation credits, excluding no-shows

The counts use Rondo's shared-family and player-before-family attribution. Exempt
units still contribute any progress, but no requirement. People outside all
obligation units have zero progress. A requirement of 2 with one planned and one
completed duty is exported as **2 / 1 / 1**, never as a reduced requirement. Missing
or invalid source counts cause all three fields to be omitted, preserving the
last known Laposta values. The four member lists need all three numeric fields,
with `in_form=false` so subscribers cannot change these derived values.

Example recruitment segment: `vrijwilligersplicht > 0`,
`vrijwilligersingepland = 0`, `vrijwilligersafgerond = 0`.
Existing segments that interpreted `vrijwilligersplicht = 0` as completed must
be revised: the field now describes the full requirement.

### Member and parent identities in Laposta

Since Rondo Sync 0.16.3, primary and alternative member rows keep the member's
own name, birthdate and relation code, even when the mailbox also appears in
`EmailAddressParent1` or `EmailAddressParent2`. This keeps birthday messages
addressed to the person whose birthday is stored. A separate parent row supplies
the parent's salutation and has no child birthdate or relation code.

All actual member rows are allocated before standalone parents across the four
existing lists, with one occurrence of an address per list. Two siblings sharing
a mailbox therefore have two member rows and one parent row. A parent who already
has a member row through their primary or alternative email keeps that identity
and their own birthdate; no synthetic parent is added. With multiple adults at one
address, reuse their member rows only when every supplied parent name matches one
distinct adult name. Known children are excluded from adult-name resolution.

Standalone parent names use a unique nonempty `NameParent1` / `NameParent2` from
any linked child. Sportlink supplies this as one string in `voornaam`, clearing
`tussenvoegsel` and `achternaam`. Conflicting identities use `Ouder/verzorger`;
a missing name uses `Ouder/verzorger van <child>` with the child's surname fields.
`oudervan` aggregates all linked child names; parent team and age-category fields
aggregate their children's values.

Preparation reads the live lists before placing parents. A matching parent keeps
their existing list. An inherited birthdate can be cleared only when it exactly
matches a linked child's birthday and the relation code is absent or matches that
child. Occupied legacy slots, including an older adult's own birthday, are
reserved instead of overwritten; a new parent uses an empty slot. If any member
or parent cannot fit in the four lists, preparation fails before changing the
stored desired state rather than silently excluding them.

A new parent row cannot bypass an existing non-active relation in another list.
An existing matching parent remains on its list, where submission's
`suppress_reactivation` protection applies. Existing unsubscribe and notification
suppression settings remain in use. No additional birthday-name custom field is
required by this identity model.

### Step 3: Submit to Laposta

**Script:** `steps/submit-laposta-list.js`
**Function:** `runSubmit({ logger, verbose, force })`

1. Reads members from `data/laposta-sync.sqlite` where `source_hash != last_synced_hash`
2. For each changed member, calls Laposta API:
   - **New member** (no existing Laposta record): `POST /api/v2/member`
   - **Updated member**: `POST /api/v2/member` with update
3. Updates `last_synced_hash` on success
4. All calls through `lib/laposta-client.js` share one per-process queue, with at
   least 2.5 seconds between request starts across lists, reads, writes and steps.
5. After every configured list succeeds, clears verified inherited child
   birthdays on duplicate parent entries and reconciles obsolete child identities
   left at parent addresses. A single-list run or any submission error skips
   this reconciliation.

**Output:** `{ lists: [{ index, listId, total, synced, added, updated, errors }] }`

**CLI flags:**
- `--force`: Sync all members regardless of hash (ignores change detection)

### Laposta rate-limit recovery

`lib/laposta-rate-limit.js` retries explicit HTTP 429 responses at most three times
(four total attempts). It respects `Retry-After` seconds or HTTP dates while
retaining the 2.5-second minimum spacing. Missing or invalid headers use delays
of 2.5, 5 and 10 seconds. A provider cooldown longer than 60 seconds fails promptly
without retrying early. The queue retains that cooldown for subsequent calls,
including after retry exhaustion. Each HTTP attempt has a 45-second deadline.

Network failures, uncertain writes and non-429 HTTP errors are not replayed.
Original error status/details remain available to pipeline reporting. Successful
writes keep the existing upsert, unsubscribe and notification-suppression flags.
Failed items do not receive a successful sync hash and remain pending for a later
normal run. Existing caller waits remain compatible with client pacing. Separate
pipeline processes have separate queues and can still rate-limit each other.

`test/laposta-rate-limit.test.js` and `test/laposta-client.test.js` cover spacing,
provider cooldowns, exhaustion, queue recovery, retained write bodies and opt-out
protections.

After the normal desired-state submission, `sync-deceased-members.js` checks active Laposta
relations whose address belongs to a deceased person. It changes those relations to
`unsubscribed`; it never deletes them. An address remains active when the freshly prepared local
list still needs that same address for another, living relation. Parent email fields are not
treated as the deceased person's own address.

### Obsolete child identities at parent addresses

`steps/sync-stale-laposta-identities.js` handles a child who now uses a different
address while their old Laposta identity remains at a parent's mailbox. It changes
only the obsolete relation to `unsubscribed`, preserving its delivery history.

An active candidate must match a current Sportlink relation code and normalized
full name. Its address must no longer be the child's primary or alternative
email. Across the configured lists, both of these must already be active:

- The child's matching identity at a current primary or alternative address.
- A matching mailbox-owner identity at the old address. This can be a current
  member with that address, or a standalone parent without a relation code whose
  name matches the one unambiguous parent name in the source snapshot.

Unknown identities, current shared primary/alternative addresses, unresolved
mailbox-owner identities and existing `unsubscribed` or `cleaned` relations stay
untouched.

The same step can clear an inherited child birthday from a duplicate parent
entry while keeping that entry active. This requires all of the following:

- Exactly one current source member owns the mailbox through a primary or
  alternative address, and their full name matches the parent entry.
- The stored date differs from that owner's birthday and exactly matches a
  named child in `oudervan`. That child lists this mailbox as a parent address,
  does not use it as their own address, and has a different full name.
- The candidate's relation code is empty or matches that child.
- Another active entry at the same mailbox matches the owner's name, relation
  code and correct birthday.

This correction sends only `custom_fields: { geboortedatum: '' }`. It reads back
the exact member ID, mailbox and name from the active list and confirms a blank
date, including after an uncertain write error. It preserves subscriptions and
does not journal an unsubscribe. Birthday corrections are planned before obsolete
child unsubscriptions; both use the freshness and concurrency checks below.

The stored Sportlink snapshot must be complete and nonempty, with unique person
IDs, both email properties on every member and an observation at most one hour
old. Missing or invalid snapshots block cleanup. Automatic reconciliation defers
an expired snapshot without failing submission; it does not refresh the source
itself. The later former-member step retains its own refresh behavior.

Before each write, cleanup re-reads the source and all configured active lists,
checks freshness and rejects changed snapshots or candidates. For unsubscriptions,
it journals the intentional removal as `stale-identity-cleanup` before writing, so it does not
create an unsubscribe follow-up task. Even after an uncertain write error, it
reads back the exact member ID and email in Laposta's unsubscribed results rather
than replaying the write. An unconfirmed write or other cleanup error stops
further corrections and makes the submission unsuccessful.

`test/stale-laposta-identities.test.js` covers identity matching, shared addresses,
opt-outs, source validity, concurrent changes, journaling, readback, inherited
birthday checks and all-list submission gating. See the [maintenance command](/sync/operations/#retire-obsolete-laposta-child-identities)
for a scoped preview and repair.

### Former-member Laposta cleanup

After a successful Laposta submission, the People pipeline checks active list
entries against former-member email addresses. It requires a complete active
Sportlink snapshot no more than one hour old and a successful inactive download.
If the active snapshot has expired, the pipeline uses the shared Sportlink API client
to refresh both snapshots once before planning. It rebuilds the
protection list from the new active snapshot, including parent addresses.
This protects addresses shared with someone who became active in the meantime.

A failed or invalid refresh stops cleanup. The step also checks snapshot
freshness after its remote reads and before each unsubscribe. If the snapshot
expires during cleanup, further writes are blocked. It journals each change and
reads the unsubscribed state back from Laposta. The standalone cleanup tool
downloads its own snapshots and previews changes by default.

### Step 4: Sync to Rondo Club

**Script:** `steps/submit-rondo-club-sync.js`
**Function:** `runSync({ logger, verbose, force })`

1. Reads members from `data/rondo-sync.sqlite` where `source_hash != last_synced_hash`
2. Reads free fields from `sportlink_member_free_fields` table (FreeScout ID, VOG date, financial block)
3. Builds WordPress API payload with ACF fields (see field mappings below)
4. For each changed member:
   - Before creating an untracked member, checks whether the same person already exists as a standalone parent. The parent post is reused only for one exact email plus normalized full-name match, when the incoming KNVB ID is not one of that parent's known children and the post is not already mapped to another member. Ambiguous matches block creation and surface an error instead of creating a duplicate.
   - **No `rondo_club_id`**: `POST /wp/v2/people` (create new person)
   - **Has `rondo_club_id`**: `PUT /wp/v2/people/{rondo_club_id}` (update existing)
5. Stores returned WordPress post ID as `rondo_club_id`
6. Updates `last_synced_hash` on success
7. If a tracked WordPress ID was merged away, resolves `/rondo/v1/people/{id}/merge-target` and checks the survivor's KNVB ID before changing the mapping or writing fields. The same KNVB ID, or a survivor without one, permits the normal update. A different KNVB ID retires the old source instead.

Retired sources keep their original tracking row with `retired_into_knvb_id` and
an empty active payload. Reimports cannot reactivate or remove this row, including
after WordPress permanently deletes the old person. Former-member cleanup checks
the survivor's identity too, so removal of the old Sportlink source cannot make
the surviving membership inactive. A mismatched mapping without a confirmed merge
blocks writes but does not automatically retire an identity.

For a confirmed duplicate with two KNVB IDs, preserve the old ID and membership
history in a Rondo note, retire its source with `retireMemberIdentity()`, and only
then merge it into the active person using the administrator's explicit
[KNVB-ID override](/features/person-merging/#knvb-id-uitdrukkelijk-overrulen).
The old record keeps its ID in the trash; the merge audit records both IDs.
Verify the primary ID, active membership, history, account and sponsor relations
afterwards. Keep the retired tracking row; do not remap it to the survivor.
8. Then processes **parent members** (from `rondo_club_parents` table):
   - Identified by email (no KNVB ID)
   - Linked to children via ACF `relationships` field
   - Deduplicated across multiple children's parent fields
   - Exact email matching considers published and trashed people. Known children and siblings are excluded; when the remaining parent match is in trash, the existing person is restored before relationships are synchronized. A new parent is created only when no valid existing match remains.
   - Historical parent mappings that point to one of the known children are forced through synchronization even when their source hash is unchanged. The invalid mapping is cleared before parent discovery runs, preventing a child from being written back as a parent of its siblings.
   - Existing members, contacts, and sponsors can also be linked as parents. Active members, contacts, and sponsors keep their managed name and contact fields. A former member who is still a current parent keeps the historical identity and membership fields, while current parent contact and address data is refreshed from the child's Sportlink data. Standalone parent profiles continue to receive their full name and contact profile from Sportlink.

9. Publishes parent field observations from the same dated Sportlink snapshot, including unchanged parent records. Complete source slots are submitted in batches of at most 100 children; the Rondo endpoint verifies current identities and parent links, keeps pending/error states, and protects newer write confirmations. This records field numbers only and does not write to Sportlink.

Parent relationships and slot observations build their KNVB-to-person map with
`getParentSyncMembers()`. It requires non-null KNVB/person IDs and excludes every
row with `retired_into_knvb_id`, even when Sportlink still returns that identity.
The label-backfill tool uses the same filter. A retired source cannot submit links
or observations to either a deleted person or its active survivor. Recovery
tombstones remain available through the broader tracked-member lookup; do not
delete or remap them to make parent sync proceed. The regression test is in
`test/parent-slot-observations.test.js`.

To backfill existing labels without running contact, relationship, photo or email synchronization, run on the sync server as `rondo-sync`:

```bash
node tools/sync-parent-slot-labels.js                         # preview source coverage
node tools/sync-parent-slot-labels.js --knvb-id <id> --apply  # one child
node tools/sync-parent-slot-labels.js --apply                 # all complete mapped sources
```

The tool uses the stored snapshot's timestamp, never its execution time. Partial source records and duplicate KNVB IDs are excluded. An unknown/ambiguous parent remains unlabeled until a later import can resolve it.

**Output:** `{ total, synced, created, updated, skipped, errors, parents: { ... } }`

**Important:** `first_name` and `last_name` are required on every PUT request, even for partial ACF updates.

**Birthday field:** As of v2.3, birthdate is synced as `acf.birthdate` (YYYY-MM-DD) on the person record during Step 4. Previous versions used a separate `important_date` post type which is now deprecated.

After the regular active-member sync, the inactive snapshot is matched only against KNVB IDs that
already have a tracked Rondo person ID. `DateOfPassing` is written to the canonical
`datum_overlijden` field. This pass does not create people and does not refresh former-member
contact or profile fields. A successfully verified date is stored in `date_of_passing`, so repeat
runs are idempotent and a later Sportlink correction can be reconciled safely.

### Step 5: Photo Download

**Script:** `steps/download-photos-from-api.js`
**Function:** `runPhotoDownload({ logger, verbose })`

1. Queries `rondo_club_members` for members with `photo_state = 'pending_download'`
2. If none pending, returns early
3. Uses the direct `SportlinkApi` client by default
4. For each pending member, reads `member/MemberHeader` with `PublicPersonId`
5. Collects per-member failures; supplying a browser page or `direct: false` selects the browser reader
6. Extracts signed photo URL via `parseMemberHeaderResponse()` from `lib/photo-utils.js`
7. Downloads photo from CDN URL via `downloadPhotoFromUrl()` from `lib/photo-utils.js`
8. Saves to `photos/{knvb_id}.{ext}`
9. Updates `photo_state` to `'downloaded'`
10. Direct downloads run sequentially; the browser path retains 500ms-1.5s jitter

**Output:** `{ success, total, downloaded, failed, errors }`

### Step 6: Photo Upload

**Script:** `steps/upload-photos-to-rondo-club.js`
**Function:** `runPhotoSync({ logger, verbose })`

1. Queries `rondo_club_members` for `photo_state = 'downloaded'` or `'pending_upload'`
2. Uploads each photo to `POST /wp-json/rondo/v1/people/{rondo_club_id}/photo` (multipart form-data)
3. Updates `photo_state` to `'synced'` on success
4. Also handles photo **deletion**: members with `photo_state = 'pending_delete'` get their Rondo Club photo removed
5. Rate limited: 2s between uploads/deletes

The normal People log records each successful photo upload or deletion with a
timestamp, KNVB ID and Rondo person ID. Skipped or failed operations and photos
already absent are identified separately. These entries do not require verbose
mode and accompany the existing aggregate photo counts. They record operations
from deployment onward; earlier logs only contain totals and error summaries.
Every entry identifies its source as Sportlink/voetbal.nl and its destination as
Rondo. Protected manual-photo responses (`skipped: true`) count as skipped, not
uploaded. The same per-person outcomes are saved in the run summary and shown in
the dashboard. Rondo-origin exports appear in the reverse-sync run with source Rondo.

**Output:** `{ upload: { synced, skipped, errors }, delete: { deleted, errors } }`

### Step 7: Reverse Sync (Currently Disabled)

**Script:** `lib/reverse-sync-sportlink.js`
**Function:** `runReverseSync({ logger, verbose })`

Detects field changes made in Rondo Club and pushes them back to Sportlink via browser automation. Syncs contact fields (email, phone, mobile), home address fields, and administrative fields (VOG date, FreeScout ID, financial block).

## Field Mappings

### Sportlink → Laposta

See `config/field-mapping.json` for the complete mapping. Key fields:

| Laposta Field | Sportlink Source |
|---|---|
| *(email)* | `Email` |
| `voornaam` | `FirstName` |
| `tussenvoegsel` | `Infix` |
| `achternaam` | `LastName` |
| `geboortedatum` | `DateOfBirth` |
| `team` | `UnionTeams` |
| `geslacht` | `GenderCode` (Male→M, Female→V) |
| `relatiecode` | `PublicPersonId` (KNVB ID) |
| `vrijwilligersplicht` | Total active current-season requirement; `-1` for exempt/not applicable |
| `vrijwilligersingepland` | Current-season Rondo pending count |
| `vrijwilligersafgerond` | Current-season Rondo completed/credited count |

### Sportlink → Rondo Club Members

| Rondo Club ACF Field | Source |
|---|---|
| `first_name` | `FirstName` |
| `infix` | `Infix` (lowercased tussenvoegsel) |
| `last_name` | `LastName` |
| `knvb-id` | `PublicPersonId` |
| `gender` | `GenderCode` (Male→male, Female→female) |
| `birth_year` | Year from `DateOfBirth` |
| `birthdate` | `DateOfBirth` (YYYY-MM-DD format, v2.3+) |
| `datum_overlijden` | `DateOfPassing` from the inactive-member safety pass |
| `contact_info` (repeater) | `Email`, `Mobile`, `Telephone` |
| `addresses` (repeater) | `StreetName` + `AddressNumber`, `ZipCode`, `City` |
| `lid-sinds` | `MemberSince` |
| `leeftijdsgroep` | `AgeClassDescription`; for Onder 6 through Onder 19, a missing or contradictory value is derived from `DateOfBirth` and the KNVB season boundary on 1 July |
| `spelactiviteit` | `KernelGameActivities`; repeated whitespace is normalized, an explicitly empty value becomes `null` and clears the previous value, while a partial response that omits the property leaves the existing value untouched |
| `type-lid` | `TypeOfMemberDescription` |
| `freescout-id` | From `sportlink_member_free_fields.freescout_id` |
| `datum-vog` | From `sportlink_member_free_fields.vog_datum` |
| `financiele-blokkade` | From `sportlink_member_free_fields.has_financial_block` |
| `wacht_op_overschrijving` | `true` when `Tooltip` contains "overschrijving" (case-insensitive). Sportlink markeert overgeschreven leden van een andere club met de tooltip "Actie van een ander (overschrijving)" totdat de KNVB-overschrijving verwerkt is. Het veld wordt altijd weggeschreven (ook `false`), zodat de badge automatisch verdwijnt zodra Sportlink de tooltip weghaalt. |

Youth age-class corrections are logged with the KNVB ID, Sportlink value, derived value, and birthdate. The fallback is intentionally limited to Onder 6 through Onder 19; adult and special categories remain fully owned by Sportlink.

## Database Tables Used

| Database | Table | Usage |
|---|---|---|
| `laposta-sync.sqlite` | `sportlink_runs` | Raw download results |
| `laposta-sync.sqlite` | `members` | Prepared Laposta members with hashes |
| `laposta-sync.sqlite` | `laposta_fields` | Cached field definitions |
| `rondo-sync.sqlite` | `rondo_club_members` | Member → WordPress ID mapping + hashes |
| `rondo-sync.sqlite` | `rondo_club_parents` | Parent → WordPress ID mapping |
| `rondo-sync.sqlite` | `sportlink_member_free_fields` | Free fields (read by Step 4) |

## CLI Flags

| Flag | Effect |
|------|--------|
| `--verbose` | Detailed per-member logging |
| `--force` | Skip change detection, sync all members |

## Error Handling

- Each step runs in a try/catch; failures are logged but don't stop the pipeline
- Rondo Club sync failure is non-critical (Laposta sync still completes)
- Photo download/upload failures are non-critical
- All errors are collected and included in the email summary report
- Exit code 1 if any errors occurred

## Source Files

| File | Purpose |
|------|---------|
| `pipelines/sync-people.js` | Pipeline orchestrator |
| `steps/download-data-from-sportlink.js` | Sportlink direct download with browser fallback |
| `steps/prepare-laposta-members.js` | Field transformation for Laposta |
| `steps/submit-laposta-list.js` | Laposta API sync |
| `steps/download-inactive-members.js` | Focused inactive-member Sportlink search |
| `steps/sync-deceased-members.js` | Death-date and safe Laposta unsubscribe reconciliation |
| `steps/submit-rondo-club-sync.js` | Rondo Club API sync (members + parents + birthdate) |
| `steps/prepare-rondo-club-members.js` | Rondo Club member data preparation |
| `steps/prepare-rondo-club-parents.js` | Parent extraction and dedup |
| `steps/download-photos-from-api.js` | Photo download (direct API or browser) |
| `steps/upload-photos-to-rondo-club.js` | Photo upload/delete |
| `lib/photo-utils.js` | Shared photo helpers (MIME types, download, MemberHeader parsing) |
| `config/field-mapping.json` | Laposta field mapping config |
| `lib/laposta-db.js` | Laposta SQLite operations |
| `lib/rondo-club-db.js` | Rondo Club SQLite operations |
| `lib/rondo-club-client.js` | Rondo Club HTTP client |
| `lib/volunteer-obligation-sync.js` | Converts Rondo obligation units to Laposta recipient values |
| `lib/laposta-client.js` | Laposta HTTP client |
| `lib/sportlink-login.js` | Sportlink authentication |
