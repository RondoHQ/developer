---
title: "Reverse Sync (Rondo Club → Sportlink)"
---


Detects field changes made in Rondo Club and pushes them back to Sportlink Club via browser automation.

**Status: active.** Runs every five minutes, syncing contact fields, address fields, administrative fields, and queued parent/guardian relationships back to Sportlink.

See the [single-person photo pilot](/sync/photo-pilot/) for cropped profile photos. The pilot is invoked explicitly and is not part of this scheduled pipeline.

## Schedule

**Every five minutes** via `scripts/sync.sh reverse`.

```bash
scripts/sync.sh reverse                      # Production (with locking + email report)
node tools/detect-rondo-club-changes.js --verbose     # Detection only (no sync)
node pipelines/reverse-sync.js --verbose               # Contact field sync only
```

## Architecture

The reverse sync operates in two independent tracks:

```
Phase 1: Change Detection (hourly)
    Rondo Club API → lib/detect-rondo-club-changes.js → rondo_club_change_detections table

Phase 2: Sync to Sportlink (when unsynced changes exist)
    rondo_club_change_detections → lib/reverse-sync-sportlink.js → Sportlink Browser (Playwright)

Parent-slot track:
    New relationships + audited parent contact replacements → parent_slot_sync_jobs
    → MemberParentalInfo editor → verified Sportlink parent slot
    → status callback to Rondo Club
```

## Parent/guardian slot synchronization

Parent relationships use a separate incremental cursor and durable SQLite queue. One audited parent e-mail change can affect multiple children, so this track does not use the flat-field `sync_origin` shortcut.

New UI-created parent relationships queue a full parent slot containing the current name, primary e-mail address and optional phone number. Parent addresses are not part of this track because `MemberParentalInfo` has no address fields.

Existing Sportlink parent relationships are updated only from a pending Rondo profile-change audit entry containing an exact old-to-new contact replacement. A generic mismatch is ignored because a child slot may intentionally use the parent's current `email_2`. New audit events snapshot their current child targets; historical mappings and unrelated person modifications cannot authorize an overwrite.

Immediately before writing, the browser reads the child's current `MemberParentalInfo`. For an audited replacement it must find exactly one slot containing the old e-mail and a compatible parent name. It changes only `EmailAddressParent1/2`; name and phone remain untouched and are verified after saving. If the old address is absent, duplicated or attached to a conflicting name, the job stays blocked for review. New relationship jobs prefer an existing identity match or compatible partial/empty slot and may fill all three fields.

For a new relationship only, two slots containing the same valid normalized e-mail may reuse slot 2 when the new parent has a different valid address. Slot 1 is retained. Distinct/invalid addresses and an ambiguous match to the desired inbox do not authorize replacement. If Sportlink requires a missing name in retained slot 1, `resolveRetainedParentSlot()` rechecks the published child's exact KNVB identity and fills that name only from one other currently linked, published Rondo parent whose primary or secondary e-mail matches. It preserves slot 1's e-mail and phone and verifies both slots after saving. Missing or multiple identities return `parent_contact_conflict`; retries match the saved new-parent slot instead of replacing it again.

Verified writes complete the matching child-specific parent contact keys in Rondo's profile-change audit. Legacy e-mail jobs complete their older field keys after every child job for that parent has resolved. A callback failure is logged separately and never retries an already completed Sportlink write.

Jobs retry transient failures with bounded backoff. Two occupied slots without a safe identity match or duplicate-address fallback become a visible blocked/error status in Rondo. Relationship removal cancels pending work but does not clear an already written Sportlink slot in version 1.

## Tracked Fields

### Contact fields

| Field | Rondo Club ACF Field | Sportlink Page | Sportlink Selector | Type |
|---|---|---|---|---|
| `email_1` | `email_1` | /general | `input[name="Email"]` | text |
| `email_2` | `email_2` | /general | `input[name="Email2"]` | text |
| `mobile_1` | `mobile_1` | /general | `input[name="Mobile"]` | text |
| `mobile_2` | `mobile_2` | /general | `input[name="Mobile2"]` | text |
| `telephone_1` | `telephone_1` | /general | `input[name="Phone"]` | text |
| `telephone_2` | `telephone_2` | /general | `input[name="Phone2"]` | text |

### Address fields

| Field | Rondo Club ACF Location | Sportlink Page | Sportlink Selector | Type |
|---|---|---|---|---|
| `street_name` | `addresses` repeater (Home row) | /general (address section) | `input[name="StreetName"]` | text |
| `house_number` | `addresses` repeater (Home row) | /general (address section) | `input[name="AddressNumber"]` | text |
| `house_number_addition` | `addresses` repeater (Home row) | /general (address section) | `input[name="AddressNumberAppendix"]` | text |
| `postal_code` | `addresses` repeater (Home row) | /general (address section) | `input[name="ZipCode"]` | text |
| `city` | `addresses` repeater (Home row) | /general (address section) | `input[name="City"]` | text |
| `country_code` | `addresses` repeater (Home row) | /general (address section) | `select[name="CountryCode"]` | select |

Nieuwe en gewijzigde adresregels vereisen een niet-lege landnaam en ISO-landcode. Rondo gebruikt voor Nederlandse adressen standaard `Nederland` en `NL`, zodat de reverse-sync nooit een lege optie aan Sportlinks landenlijst aanbiedt.

### Administrative fields

| Field | Rondo Club ACF Field | Sportlink Page | Sportlink Selector | Type |
|---|---|---|---|---|
| `datum_vog` | `datum-vog` | /other | `input[name="Remarks8"]` | text |
| `freescout_id` | `freescout-id` | /other | `input[name="Remarks3"]` | text |
| `financiele_blokkade` | `financiele-blokkade` | /financial | `input[name="HasFinancialTransferBlockOwnClub"]` | checkbox |

## Phase 1: Change Detection

**Script:** `lib/detect-rondo-club-changes.js`
**Function:** `detectChanges(options)`

Agent record edits can use [`rondo/update-record`](/api/abilities/#update-a-record).
It routes canonical field changes through the app's REST pipeline and advances the
WordPress modification time queried below. Supply the last-read values in
`expected_fields`; do not replace this path with generic post-meta writes.
A saved Rondo value does not confirm Sportlink delivery or bypass sync eligibility.

### How It Works

1. Read `last_detection_at` from `reverse_sync_state` table
2. Query Rondo Club API for members modified since that timestamp: `GET /wp/v2/people?modified_after=...`; transient 5xx, timeout, deadline, DNS, and connection-reset failures retry up to three times with 1s/2s/4s backoff, while permanent 4xx errors fail immediately
3. For each modified member:
   - **Skip contacts** where `person_type == 'contact'`; contacts are local Rondo Club records and are never synced to Sportlink, even if stale data contains a KNVB ID
   - Look up local record in `rondo_club_members`
   - **Skip** if `sync_origin == 'sync_sportlink_to_rondo_club'` (avoids infinite loops — this change came from forward sync)
   - Compute SHA-256 hash of all tracked fields
   - Compare to stored `tracked_fields_hash`
   - If hash differs, compare individual fields to find which ones changed
   - Log each changed field to `rondo_club_change_detections` table
4. Update `last_detection_at` in `reverse_sync_state`

### Infinite Loop Prevention

The `sync_origin` column on `rondo_club_members` tracks who last modified the record:

| Value | Meaning |
|---|---|
| `user_edit` | Manual edit in Rondo Club UI |
| `sync_sportlink_to_rondo_club` | Forward sync (Sportlink → Rondo Club) |
| `sync_rondo_club_to_sportlink` | Reverse sync (Rondo Club → Sportlink) |

Change detection skips members where `sync_origin == 'sync_sportlink_to_rondo_club'` because those changes came from Sportlink and don't need to be pushed back.

## Phase 2: Sync to Sportlink

**Script:** `lib/reverse-sync-sportlink.js`
**Functions:** `runReverseSync(options)` (contact fields) / `runReverseSyncMultiPage(options)` (all fields)

### How It Works

1. Fetch active changes from `rondo_club_change_detections` (where both `synced_at` and `superseded_at` are NULL)
2. Re-read each pending Rondo person and mark queued values that no longer match the current canonical field as superseded
3. Group the remaining changes by member and by Sportlink page (general / other / financial)
4. Launch headless Chromium and log into Sportlink
5. For each member with changes:
   - Navigate to the appropriate Sportlink page(s)
   - Enter edit mode
   - Fill each changed field (text input or checkbox)
   - Save the form
   - Verify saved values by reading them back
   - Mark changes as synced (`UPDATE ... SET synced_at = ...`)
   - Update `{field}_sportlink_modified` timestamp in `rondo_club_members`
   - Set `sync_origin = 'sync_rondo_club_to_sportlink'`
6. Wait 1-2 seconds between members (rate limiting with random jitter)

### Retry Logic

- Up to 3 attempts per member with exponential backoff (1s, 3s, 7s)
- Session timeout detection recognizes both Sportlink's legacy authentication path and the current `idm.sportlink.com` identity-provider host. If a silent token refresh lands on the dashboard instead of the requested member page, navigation retries that member page once before failing.
- **Fail-fast for multi-page:** if any page fails, no timestamps are updated; all changes remain unsynced for retry on next run
- A disabled Sportlink save button with a visible validation message is parked as **action required** for 24 hours. Rondo's change log receives the repair reason and the operator receives one action email. The five-minute pipeline remains successful, so the parked item does not send a failure email every run. A daily retry resumes automatically after the underlying Sportlink data is repaired.

## Conflict Resolution

**Script:** `lib/conflict-resolver.js`
**Function:** `resolveFieldConflicts(member, sportlinkData, rondoClubData, db, logger)`

When both Sportlink and Rondo Club have modified the same field, conflict resolution determines which value wins.

### Resolution Rules

Each tracked field has two timestamp columns in `rondo_club_members`:
- `{field}_rondo_club_modified` — when forward sync last wrote this field to Rondo Club
- `{field}_sportlink_modified` — when reverse sync last wrote this field to Sportlink

Resolution logic:

| Condition | Winner | Reason |
|---|---|---|
| Both timestamps NULL | Sportlink | Default (forward sync is primary) |
| Only Sportlink has timestamp | Sportlink | Has modification history |
| Only Rondo Club has timestamp | Rondo Club | Has modification history |
| Both have timestamps, within 5 seconds | Sportlink | Grace period (clock drift tolerance) |
| Both have timestamps, Rondo Club >5s newer | Rondo Club | More recent edit |
| Both have timestamps, Sportlink >5s newer | Sportlink | More recent edit |
| Values match (timestamps differ) | Neither | No conflict (same data) |

The 5-second grace period handles minor clock differences between systems.

### Conflict Audit Log

All resolutions are logged to the `conflict_resolutions` table:

```sql
SELECT knvb_id, field_name, sportlink_value, rondo_club_value,
       winning_system, resolution_reason, resolved_at
FROM conflict_resolutions
ORDER BY resolved_at DESC;
```

## Database Tables

### rondo_club_change_detections

Audit log of all detected changes.

| Column | Description |
|---|---|
| `knvb_id` | Member KNVB ID |
| `field_name` | Which field changed |
| `old_value` | Previous value |
| `new_value` | New value |
| `detected_at` | When the change was detected |
| `rondo_club_modified_gmt` | WordPress modification timestamp |
| `detection_run_id` | ID of the detection run |
| `synced_at` | When change was synced to Sportlink (NULL = not yet synced) |
| `superseded_at` | When a newer Rondo edit made the queued value obsolete |
| `next_attempt_at` | Earliest retry time for a parked action-required change |
| `last_error` | Latest Sportlink validation reason |
| `action_required_at` | When the operator was first asked to repair the item |

### reverse_sync_state

Singleton table tracking detection progress.

| Column | Description |
|---|---|
| `id` | Always 1 |
| `last_detection_at` | Timestamp of last detection run |
| `updated_at` | When this record was last updated |

### conflict_resolutions

Audit log of conflict resolution decisions.

| Column | Description |
|---|---|
| `knvb_id` | Member KNVB ID |
| `field_name` | Conflicting field |
| `sportlink_value` / `rondo_club_value` | Values from each system |
| `sportlink_modified` / `rondo_club_modified` | Timestamps from each system |
| `winning_system` | Which system's value was kept |
| `resolution_reason` | Why (e.g., `rondo_club_newer`, `grace_period_sportlink_wins`) |

### rondo_club_members (reverse sync columns)

Per-field modification timestamps added to the existing table:

| Column Pattern | Example |
|---|---|
| `{field}_rondo_club_modified` | `email_rondo_club_modified` |
| `{field}_sportlink_modified` | `email_sportlink_modified` |
| `sync_origin` | Last edit source |
| `tracked_fields_hash` | Hash for quick change detection |

## Source Files

| File | Purpose |
|------|---------|
| `lib/detect-rondo-club-changes.js` | Change detection (Rondo Club API → SQLite) |
| `lib/reverse-sync-sportlink.js` | Sync to Sportlink (SQLite → Sportlink browser) |
| `lib/conflict-resolver.js` | Timestamp-based conflict resolution |
| `lib/sync-origin.js` | Constants and utilities for sync origin tracking |
| `tools/detect-rondo-club-changes.js` | CLI for running detection standalone |
| `pipelines/reverse-sync.js` | CLI for running contact field sync |
| `steps/reverse-sync-contact-fields.js` | CLI alias for contact field sync |

## Example Flow

1. **Forward sync** downloads member email from Sportlink, writes to Rondo Club → sets `sync_origin = 'sync_sportlink_to_rondo_club'`
2. **User** edits email in Rondo Club UI → WordPress updates `modified_gmt`
3. **Change detection** (hourly): queries Rondo Club API for recently modified members
   - Finds the member, sees `sync_origin != 'sync_sportlink_to_rondo_club'` (user edit happened after)
   - Computes tracked fields hash, detects email changed
   - Logs to `rondo_club_change_detections`: email, old value, new value
4. **Reverse sync**: reads unsynced changes from `rondo_club_change_detections`
   - Opens Chromium, logs into Sportlink
   - Navigates to member's /general page
   - Enters edit mode, fills email field, saves
   - Verifies saved value
   - Marks change as synced, updates `email_sportlink_modified`, sets `sync_origin = 'sync_rondo_club_to_sportlink'`
5. **Next forward sync**: downloads email from Sportlink (now matches Rondo Club value) → no change detected → no API call

### Audited parent contact replacements

New profile audits contain a `parent_sync` snapshot for each effective parent e-mail or phone change, including the exact child IDs. `reconcileParentContactChanges()` combines pending audited values into the existing per-parent/per-child queue (`replace_contact`). A later phone change preserves an outstanding e-mail replacement in that job. Legacy e-mail-only audits remain supported.

Immediately before writing, the worker rechecks the reciprocal parent/child relationship, the child's active KNVB identity and the parent's current target values. The browser locates one existing slot using the parent name and known old/current e-mail identities; it applies only audited contact changes whose old values match. Names, unrelated contact fields and the other parent's slot remain intact. Ambiguity or conflicting old values requires manual attention.

Successful writes are read back from `MemberParentalInfo` and reported separately for each `parent_{child_id}_{field}` audit key. Failed writes retain the retry policy and report `failed` or `action_required`. Existing historical `local_only` audits require an explicitly scoped repair, rather than a global replay.
