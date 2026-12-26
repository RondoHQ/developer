---
title: Profile photo sync to Sportlink
---

## Behaviour

Rondo Club 35.62.0 queues manually uploaded profile photos for Sportlink. The existing five-minute reverse-sync pipeline processes up to 25 pending photos per run when `RONDO_PHOTO_SYNC_ENABLED=1` on the sync server. People see whether their photo is pending, sending, confirmed or needs review.

Both WordPress and the worker enforce **1 July through 31 October inclusive**, using `Europe/Amsterdam`, including the Dutch-midnight UTC boundaries. Outside this window uploads remain in Rondo and wait for the following permitted season. Former members, local contacts and people without a KNVB ID cannot be exported. Existing photos are not backfilled automatically.

Rondo remains authoritative for a manually uploaded photo. Forward imports use `source=sportlink` and preserve these photos even after successful confirmation, preventing stale imports and echo loops. Later Sportlink-side edits therefore do not replace a manually managed Rondo photo; make subsequent changes in Rondo. Photos that were never manually queued retain their existing Sportlink import behaviour.

## Sportlink photo imports

The Rondo photo endpoint saves Sportlink imports and manual uploads in
[private member storage](/features/member-media/). The upload still returns an
attachment ID. Its image URLs are intended for the signed-in app. Reverse sync
reads photo bytes through the administrator-only photo job endpoint.

Scheduled People sync and individual member sync select the most recently modified
supported photo file in the sync server's cache. Sportlink may change a photo from
JPEG to PNG (or another supported format); older files can remain, but must not
take precedence over the newly downloaded photo. Since Rondo Sync 0.11.5, file
modification time determines the selection instead of a fixed extension order.
Previously affected records need a targeted photo re-upload because their photo
date may already have been marked as synced. Manual Rondo photo protection still
applies.

### Import download errors

Photo-download failures retain a diagnostic `error` in the failed result: HTTP
status, a response smaller than 100 bytes, or the underlying fetch/filesystem
exception. The People run summary and dashboard can therefore show causes such
as a photos-directory permission failure instead of only a generic download error.
This does not mark the photo as successfully downloaded or change its retry state.

## Sportlink photo removal

When the source removes an imported photo, Sync calls the administrator/integration
`DELETE /rondo/v1/people/{id}/photo` route with the current `knvb_id`. Club verifies
identity, attachment ownership and Sportlink provenance under the photo lock.
Manual and unverified photos are preserved. Unshared private imported files and
recorded derivatives are purged; other references keep shared files intact.

For a member linked to a Club person, the worker advances `pending_delete` to
`no_photo` only after HTTP 200 with `success: true` and a known outcome. `deleted` increments the deletion count;
`absent`, `manual_photo_protected` and `unverified_photo` are processed skips.
HTTP 404, including `rest_no_route`, is a failure requiring retry, as are 403/409/5xx,
malformed JSON, missing confirmation and unknown outcomes. An absent route is
never proof that the photo is already gone. A member without a Club mapping is
a separate processed skip; no remote deletion is attempted.

Club retains a revision-independent cleanup plan for an interrupted private-file
removal. Retry completes the old plan and preserves any newly uploaded replacement.
See [the API contract](/api/people/#remove-a-sportlink-profile-photo) for status and
outcome details. This does not add reverse photo deletion in Sportlink.

## Photo change logs

Successful photo saves appear in **Relaties → Wijzigingslog** (`/people/wijzigingslog`).
Each entry keeps the person, actor, time, previous/new attachment IDs and a source:
`rondo` for manual Rondo uploads (including household self-service), or `sportlink`
for imports, displayed as **Sportlink/voetbal.nl**. The import cannot determine
whether the original edit was made in Sportlink or voetbal.nl.

Protected imports return HTTP 200 with `skipped: true`; this is a processed skip,
not a saved photo. They create no photo audit entry and increment the People
pipeline's skipped count, not its changed count. Invalid or unconfirmed responses
remain errors. Historical counters are not rewritten because their responses were
not retained.

Rondo photo log entries show the separate PhotoSync delivery status. A later
replacement is labelled **Later vervangen**. Photo audit entries never enter the
contact-field reverse-sync queue. Existing contact audit entries retain source Rondo.

People and reverse-sync run details also show individual photo outcomes with KNVB
ID, Rondo person ID, source, destination and result. Text logs use the same source
labels; reverse export keeps source Rondo even after Sportlink confirms the save.
These detailed records begin with this deployment; no historical events are invented.

## Queue and concurrency

Jobs live in native person metadata: `_rondo_photo_sync` contains the revision UUID, attachment ID, KNVB ID, state and timestamps; `_rondo_photo_sync_state` is the query index. States are `pending`, `sending`, `review`, `synced` and `local_only`. A new manual upload supersedes pending work. Eligibility, thumbnail and KNVB identity are rechecked before export and claim.

A per-person Options API lock serializes uploads and claims. A crashed lock fails closed; inspect the exact `rondo_photo_lock_{person_id}` option before clearing it. The worker reads all candidate pages before changing job states, so a shrinking queue cannot skip a person. The existing reverse-sync process lock and the per-job claim prevent duplicate sends.

The worker reads the current Sportlink image fingerprint, checks it again before claiming and immediately before uploading, then verifies a changed image and nonempty photo date after reopening the exact profile. Photo bytes, signed CDN URLs and claim tokens are not logged. WordPress exports a bounded JPEG using its image editor; the user's selected crop is preserved.

Since Rondo Sync 0.16.2, profile reads accept only a successful `GET` response
from `MemberHeader` whose `PublicPersonId` matches the requested KNVB ID. Failed
responses during redirects or session recovery, another member's response and
preflight requests cannot supply the photo state. The exact profile route and
visible relation code must also match. A navigation or header-read failure gets
one fresh read attempt; after two failed attempts the read fails. This retry does
not repeat an upload or an uncertain post-upload job.

An uncertain upload or acknowledgement becomes `review` or stays `sending`. Neither state is automatically retried. A successful HTTP click alone is not confirmation; inspect the actual Sportlink photo before resolving an uncertain job. Administrators can complete an already-verified sending job through the revision-and-token-bound endpoint. Keep the current attachment and revision when investigating; never re-upload blindly after a timeout.

## REST API

Only administrators can use the queue and job endpoints:

- `GET /rondo/v1/photo-sync-jobs?page=1&per_page=50`: valid pending jobs, `next_page` and calendar window. Maximum page size 100; no image bytes or claim tokens.
- `GET /rondo/v1/people/{id}/photo-sync-job`: the exact current job without its token.
- `GET .../photo-sync-job?include_file=true`: pending, in-season JPEG export as base64 with SHA-256.
- `POST .../photo-sync-job`: `action=claim`, `complete` or `review`, with `revision` and `knvb_id`. Completion/review also require the returned `claim_token`; completion requires `sportlink_photo_date` and `verified_sha256`.
- `POST /rondo/v1/people/{id}/photo`: existing upload endpoint with `source=manual` by default. `source=sportlink` is administrator-only and returns a successful skip for protected manual photos.

The person REST response exposes a human-readable `photo_sync_status`. On the person page, a small icon at the bottom right of the photo replaces the status paragraph and seasonal upload notice: green check for `synced`, amber clock for `pending`, `waiting_window`, `sending` or `review`. The full status message remains the icon's accessible label and tooltip. No icon appears without a photo, KNVB ID or known sync status, or for `local_only`. There is no reverse-photo-delete operation.

## Deployment and first uploads

Deploy rondo-sync's source marker first, with automatic processing disabled. Then deploy the WordPress queue and confirm the explicitly selected initial uploads before setting `RONDO_PHOTO_SYNC_ENABLED=1`. No new cron schedule is needed. Run sync commands only as `rondo-sync` in `/srv/rondo-sync` on the production sync server.

For one reviewed person, preview first:

```bash
node tools/sync-person-photo.js --person-id PERSON_ID --knvb-id KNVB_ID
```

Then pass the returned revision and fingerprint to `--apply`:

```bash
node tools/sync-person-photo.js --person-id PERSON_ID --knvb-id KNVB_ID --revision REVISION --expected-photo-hash HASH --apply
```

The initial two uploads were selected explicitly by the user after saving new Rondo crops. Their current attachment IDs, KNVB IDs and image hashes must still match before queueing; do not turn this into a general backfill. Visual crop verification in Sportlink is part of initial acceptance because Sportlink may re-encode the image.

On 12 September 2026, both explicitly selected production photos were uploaded successfully and their stored Sportlink crops visually matched the Rondo exports. One profile had no existing Sportlink photo; the other replaced an older photo. The initial read-only dashboard redirect was corrected by reusing the existing checked-navigation helper before either upload. Both jobs have confirmed photo dates and image fingerprints.

Automatic processing was then enabled with explicit approval for future manually changed photos of linked members within the permitted season. The production flag was read back as enabled and the deployed queue completed successfully with no pending jobs, confirming that the two completed uploads were not offered again. The existing five-minute cron schedule remains in use.
