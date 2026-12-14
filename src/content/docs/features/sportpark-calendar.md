---
title: "Sportpark calendar"
---

The **Sportparkkalender** page at `/bestuur/sportparkkalender` lets users with the `rondo_bestuur` or `rondo_accommodatiemanager` role and administrators (`manage_options`) maintain whole-day closures and events. `UserRoles::can_access_sportpark_calendar()` guards every calendar REST endpoint and supplies `can_access_sportpark_calendar` in `/rondo/v1/user/me`. Navigation and the direct route use this flag. An accommodation manager can use the calendar independently of `can_access_bestuur`; the separate `rondo_accommodatiebeheerder` role does not grant this access.

## Storage and dates

`rondo_park_closure` is a private, non-REST-exposed WordPress post type. Title and nullable description use native post columns; `created_by`, `created_at` and `updated_at` derive from the post author and UTC timestamps. Updates preserve the author. `starts_at` and `ends_at` are registered native date fields, compact `Ymd` in post metadata and `YYYY-MM-DD` in REST. Both dates are inclusive, interpreted in the club timezone. Overlapping periods are allowed; removing one never opens a day still covered by another. Deletion uses the WordPress trash.

## Events

Events share `rondo_park_closure` storage and the same routes. Set `fields.event_color` to `blue`, `green`, `violet` or `rose` when creating an event; closures omit this field. Events appear as coloured dots alongside closure highlighting. They never block template expansion, trigger task conflicts or cancel shifts, and reject `existing_tasks`. Existing entries cannot switch between closure and event; an event can change to another valid colour. Dates remain inclusive.

## API

All routes require calendar access as described above:

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/rondo/v1/sportpark/closures?year=2032` | All periods overlapping that year |
| POST | `/rondo/v1/sportpark/closures` | Create a period |
| GET | `/rondo/v1/sportpark/closures/{id}` | Read a period |
| PUT / PATCH | `/rondo/v1/sportpark/closures/{id}` | Partially update a period |
| DELETE | `/rondo/v1/sportpark/closures/{id}` | Trash a period |

Writes accept `title`, nullable `description`, and partial canonical dates under `fields`. Invalid dates, reversed intervals and unknown domain fields return HTTP 400. Author and audit timestamps are server-owned.

If any published or draft, non-cancelled shift overlaps the period, the write returns HTTP 409 `closure_conflicts` without saving. The response contains `data.conflicts` (including titles, dates, assignee counts, `can_cancel` and `credit_awarded`) and `data.conflict_token`. The client must resubmit with `existing_tasks: "keep"` or `"cancel"` and that token. Changed dates, task status or task counts require a refreshed confirmation.

Cancellation uses the existing locked `MemberShifts::cancel_shift()` flow, retaining assignments and cancellation/credit audit metadata and sending the standard notifications. Completed or already-started shifts are preserved by this bulk flow. Correct them individually through the [shift cancellation endpoint](/features/volunteer-shifts/#attendance-and-corrections). A saved response returns `closure`, `cancelled`, `failed`, `notification_warnings`, `notifications_sent` and `credited_signups`; the UI reports partial failures explicitly. Unreachable recipients are reported without exposing contact details. Manual tasks are included in the review but remain untouched when the user chooses keep.

## Automatic expansion

`ShiftTemplateExpander::expand_template()` loads overlapping closures once per template and skips every closed date. Cron, template-save expansion, manual rollout and rerun all use this method. Closure writes and template expansion share a native option lock; busy expansion returns zero so a later run can retry. Locks older than five minutes recover after a crashed request, matching the existing training-lock convention.

Manual shift or activity creation is not blocked. Deleting a closure allows later template expansion to fill missing dates; it never reopens previously cancelled shifts. The existing template/start-time deduplication preserves cancelled records.

## Verification

`SportparkClosuresTest` covers all endpoint permissions, CRUD, native field storage, leap days, inclusive and overlapping periods, year boundaries, stale conflict confirmation, cancellation history and notifications, overnight shifts, manual shifts and template skipping. JavaScript calendar tests cover Monday-first layout, leap days and highlighting overlapping periods.
