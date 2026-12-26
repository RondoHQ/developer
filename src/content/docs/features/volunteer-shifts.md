---
title: "Volunteer shifts (diensten)"
---

Diensten are the club's volunteer shifts: a bardienst on Saturday morning, a cleaning
round after a tournament, a stint on the terreinonderhoud crew. Members claim them
themselves at `/vrijwillig`; coordinators plan them, fill the gaps, and chase what is
left over.

## Data model

Four post types, in the order they feed each other:

| Post type | Purpose |
|---|---|
| `dienst_type` | Catalogue entry: kantine bar, schoonmaak, terreinonderhoud. Carries the rules — `vog_required`, `iva_required`, `required_pool`, `default_capacity`, colour, and the reminder/cancellation e-mail templates. |
| `shift_template` | A recurring rule: "every Saturday 07:30–12:00, kantine bar, capacity 2", bounded by `active_from` / `active_until`. |
| `dienst_shift` | A concrete shift in time. Either expanded from a template by cron, or created ad hoc. |
| `taakuitleg` | Instructions for a task, linked to one or more diensttypes. See [Taakuitleg](/features/taakuitleg/). |

A `dienst_shift` carries `dienst_type_id`, `template_id`, `capacity`, `start_datetime`,
`end_datetime`, `status` (`open` / `vol` / `voltooid` / `geannuleerd`), `notes` and
`iva_waived`.

`open` is both the registered default and the value submitted by the ad-hoc shift form.
The native field layer materializes an explicitly submitted scalar default as post meta,
because `WP_Query` cannot filter a registry-only default. The member and management
calendar queries also treat a missing status row as `open`, so older affected shifts stay
visible.

The diensttype form labels `required_pool` as **Vereiste commissie** and lists all
published commissies alphabetically. When selected, member-facing shift endpoints hide
that type's shifts from everyone who has no current `work_history` entry for the commissie;
coordinators retain visibility in the management calendar.

### Assignments are meta, not an entity

There is no assignment post type. A shift's `assigned_persons` meta holds an array of
`person` post IDs, with per-person side meta alongside it:

| Meta key | Meaning |
|---|---|
| `_shift_signup_at_{person_id}` | When the assignment was made. Drives the 30-minute cancellation grace and the "recente aanmeldingen" overview. |
| `_shift_signup_user_{person_id}` | Which WordPress account made it — a parent using a child's account, for instance. |
| `_shift_assigned_by_{person_id}` | The coordinator who assigned this person, when it was not a self-signup. Survives cancellation. |
| `_shift_assigned_at_{person_id}` | When that assignment happened. |
| `_shift_retroactive_at_{person_id}` | When a coordinator added a helper after the shift ended; preserved when people are merged. |
| `_shift_attendance_log` | Append-only added/removed records with person, actor and timestamp for retrospective corrections. |
| `_shift_assignment_mode_{person_id}` | `assigned` for an explicit duty; `signup` or missing preserves normal self-cancellation rules. |
| `_shift_email_assignment_sent_{person_id}` | Transport acceptance time of the duty assignment notice. |
| `_no_show_{person_id}` | Private no-show marker with actor, timestamp and optional note, set by an administrator or volunteer coordinator from shift start until 72 hours after its end. |
| `_shift_customized` | The shift was edited by hand, so template re-rollout must never overwrite or delete it. |

Because `assigned_persons` is a single serialized value, every mutation runs inside
`MemberShifts::with_shift_write_lock()` using a site-scoped MySQL named lock.
The shift metadata cache is refreshed after acquiring it, so capacity is checked
against the current stored assignments. A busy lock returns HTTP 503 `shift_busy`;
connection termination releases it without an expiring option. Two members claiming
the last spot would otherwise overwrite each other. See [database locks](/architecture/concurrency/#database-named-locks).

## How shifts come into existence

`ShiftTemplateExpander` expands every active template into concrete shifts. It runs
nightly (`rondo_expand_shift_templates`), on template save, and on demand via
`POST /rondo/v1/shift-templates/expand` with an explicit `until` date.

Expansion runs **to the end of the season** — `SeasonKey` defines that as 1 July to
30 June — with a 93-day floor so a run in late June still produces a usable calendar
while next season's templates are being set up. It is idempotent: shifts are de-duped
on (`template_id`, `start_datetime`), so the nightly run creates almost nothing after
the first one.

Re-rolling a template (`rerun_template()`) deletes and regenerates its future shifts,
but preserves any that were customised, cancelled, or already have signups.

## Signup windows

The whole season is planned at once, but it does not all open at once — otherwise the
autumn fills with people who wanted a quiet spring dienst. `ShiftSignupWindow` decides:

- **First half** (July–December): open from the start of the season.
- **Second half** (January–June): opens on a club-configured month-day, default
  `11-01`, stored in `ClubConfig::OPTION_VOLUNTEER_SECOND_HALF_OPENS`. A month-day
  rather than a date, so it holds every season without an annual edit.
- **A future season**: closed outright until that season starts, including its autumn
  half — which would otherwise look open, because July–December always is.

The split itself is not configurable, and deliberately so: `SeasonKey` already puts the
boundary at 1 January by construction, and a second definition of "season half" could
drift from the obligation calculator that shares the same season.

Two properties worth preserving if you touch this:

1. **Closed shifts stay in the calendar response.** The window is not part of
   `member_shift_block_reason()`, whose callers all `continue` and thereby hide a
   shift. A calendar day whose shifts are all closed gets the `locked` state rather
   than the red that means "sign up here". The member interface hides the complete
   signup period containing those locked days until that period opens; the manager
   calendar continues to show the whole season.
2. **Coordinators are not gated.** Planning is not racing for a slot, so
   `add_assignee()` ignores the window entirely.

## Signing up

`POST /rondo/v1/shifts/{id}/signup` enforces, in order: active membership
(`VolunteerEligibilityService::may_volunteer()`), VOG validity, IVA validity unless the
shift sets `iva_waived`, pool membership when the diensttype names a `required_pool`,
the signup window, then — inside the lock — capacity and the shift's status.

An overlap with another assignment returns `409 overlap_warning` with `can_force: true`
rather than refusing outright; the member confirms and retries.

Members may cancel until 21 days before the shift, or within 30 minutes of signing up
(`CANCEL_DEADLINE_DAYS`, `CANCEL_GRACE_SECONDS`). After that only a coordinator can
remove them.

## Coordinators

The capability also grants the full `dienst_shift` capability map. Coordinators can therefore edit
a concrete shift regardless of which user originally created it. The standalone editor derives the
stored post title from the selected diensttype and local start time on every save, so changing a
shift time cannot leave the old time behind in its title.

Holders of the `vrijwilligers` capability manage the programme. Beyond the CPTs, they can:

| Endpoint | Purpose |
|---|---|
| `GET /rondo/v1/shifts/{id}/assignable-people?search=` | Candidates for this shift, with a `block_reason` on anyone who cannot take it. Blocked people are listed rather than filtered out — a coordinator who cannot find someone concludes the search is broken. |
| `POST /rondo/v1/shifts/{id}/assignees` | Put a person on an upcoming shift under normal rules, or use `retroactive: true` to record a finished shift's helper. |
| `DELETE /rondo/v1/shifts/{id}/assignees/{person_id}` | Remove an ordinary assignee with notification, or correct a retrospectively added helper without mail. |
| `POST /rondo/v1/shifts/{id}/cancellation` | Cancel the whole shift, with audited credit rules and notifications. |

### Attendance and corrections

Administrators and holders of `vrijwilligers` can mark an assigned person absent through `POST /rondo/v1/shifts/{id}/no-show` with `person_id` and optional `note` (at most 1000 characters). Marking requires a published, started shift with status `open`, `vol` or `voltooid`, valid local start/end times, and no more than 72 hours since its end. Duplicate marks return 409; an expired window returns 410. `revert: true` removes an existing marker (409 if absent). The original signup stays intact; undo a no-show before removing the assignment.

The editor exposes `no_shows` and `can_mark_no_show` only to coordinators/administrators. `GET /rondo/v1/shifts/no-shows` supplies the private overview at `/vrijwilligers/no-shows`, searchable by person, shift and note. Both overview and authorized editor responses use `Cache-Control: private, no-store`. Ordinary cancellations are omitted from this list; correction cancellations retain their no-shows.

A started or completed shift can be cancelled as an attendance correction through `POST /rondo/v1/shifts/{id}/cancellation`. Supply a nonempty `reason` and explicit boolean `correction_credit`; omission returns 409. It stores variant `correction`, keeps assignments and sends no cancellation mail. Future shifts retain the existing 48-hour credit rule and reject a correction override. No-shows never earn credit, even when the corrected shift awards credit to other assignees; the personal shift response reflects this exception.

### Email after coordinator removal

This notification flow applies to ordinary assignments; retrospective corrections are silent.

Removing one assignment sends that person an immediate Dutch email with the task,
date and start/end times, explaining that a coordinator has removed their signup.
The shift stays open for the remaining volunteers. The email links to `/vrijwillig`
without promising cancellation credit or claiming that the entire shift is cancelled.
The recipient follows `CommunicationPolicy::primary_email()`, including its contact restrictions.

The DELETE response adds `notification: { sent, reason }`. `sent: true` means the
mail transport accepted the message, not that inbox delivery was confirmed.
Otherwise `reason` is `no_email`, `invalid_shift`, or `send_failed`; the assignment
is still removed and the coordinator sees a warning to inform the person directly.
The removal confirmation dialog announces the email before the coordinator proceeds.

The shift stores `_shift_email_removal_status_{person_id}` (`sent` or the failure
reason) and `_shift_email_removal_sent_{person_id}` for successful sends. These
describe the latest removal; a failed later send clears an older success timestamp.
Repeated DELETE requests return `assignee_not_found` and do not send another mail.
A new assignment followed by another removal does send a new mail. Earlier removals
are not backfilled, and member self-cancellation keeps its existing behavior.

### Statistics dashboard

The coordinator page at `/vrijwilligers/statistieken` provides one season-level overview without
exposing person names. It combines five headline metrics with the assignment share and fill rate per
task type, the cumulative signup trend, assignment distribution, obligation progress, and upcoming
shifts with open spots. The season selector is stored in the `seizoen` URL parameter, so a filtered
view can be bookmarked.

The page uses one aggregated request:

`GET /rondo/v1/volunteer-statistics?season=YYYY-YYYY`

The endpoint requires `manage_options` or `vrijwilligers`. It queries published `dienst_shift`
posts inside the selected 1 July–30 June season, excludes shifts whose status is `geannuleerd`, and
counts only the person IDs still present in `assigned_persons`. Task-type colours and names come
from the linked `dienst_type`. Signup trend dates prefer `_shift_signup_at_{person_id}` and fall back
to `_shift_assigned_at_{person_id}`; assignments without either timestamp are reported separately.
Upcoming shortages are limited to active shifts in the next 30 days. The response contains only
counts and shift identifiers for drill-down, never names or contact details.

The `account_trend` series contains `{ date, count, cumulative }` points for all existing site
accounts, across all seasons and roles. It uses WordPress `user_registered` (UTC), groups
registrations by calendar day in the site timezone, and excludes invalid or future dates. Deleted
accounts no longer contribute. The season selector does not filter this series; the panel states
its all-time scope. The chart shares the signup chart component and shows both the cumulative
total and the number created today. No account IDs, names, or email addresses are returned.

The `by_team` array powers **Overzicht per team** in the **Per team** tab on the same page.
The default **Algemeen** tab contains the existing aggregate statistics and charts.
`tab=teams` selects the team tab in the URL; changing tabs preserves `seizoen`, and
changing seasons preserves the active tab. The table hides rows with `people_count=0`
and shows an empty state when no populated teams remain. Rondo Bestuur,
Rondo Vrijwilligers and administrators can read it through the existing statistics
permission; full Teams access is not required. Rows expose only `id`, `name`, `activiteit`,
`people_count`, `account_count`, `required_count` and `assignment_count`, ordered
naturally by team name. The UI shows the playing day from `activiteit` beside the name, so Saturday and Sunday teams with the same name remain distinguishable; missing activity adds no label. The API still includes published teams without members with zeroes; the table filters them out.

- `people_count` counts current players and staff plus their linked parents, each
  person once per team. Duplicate roles, siblings with the same parents and a parent
  who is also on the roster do not inflate this count. Former/deceased team members,
  unpublished people, ended or future memberships, and inactive undated memberships
  do not contribute as team members. Existing parent records can still count even
  when the parent is a former club member.
- `account_count` counts distinct existing WordPress accounts linked to those people.
  Both `_rondo_wp_user_id` and `rondo_linked_person_id` are supported; duplicate
  links and deleted accounts do not inflate the count.
- `required_count` sums the season obligation of each roster member after the shared
  exemption policy. A child's family obligation counts in full for that child, even
  when siblings are in the same team. This is the total requirement, not the remainder.
- `assignment_count` sums current non-cancelled season assignments for those roster
  members or their associated family obligation. Completed assignments and no-shows
  remain registrations; withdrawn assignments and cancelled shifts do not count.
  Exempt members' registrations still count. Family registrations can repeat for
  each child, so team rows must not be summed into a unique club total.

Team membership, parent links and accounts are always current; only the duties and
registrations use the selected season. This scope is stated on the page. The browser
receives no person or account IDs, and team names do not link to restricted team pages.

The coordinator editor offers **Indelen** (record an agreement using the normal signup rules)
and **Dienst toewijzen** (an explicit duty with a 21-day cancellation deadline and no signup grace period).
`POST /rondo/v1/shifts/{id}/assignees` accepts `assignment_mode: "signup" | "assigned"`,
defaulting to `signup` for existing callers. For upcoming assignments, both modes enforce capacity, certificate and pool
requirements, overlap checks and coordinator permissions. Existing assignments are not converted
by retrying the endpoint in another mode; remove and re-add deliberately instead.

Both modes write `_shift_signup_at_` for reporting. Members can cancel an explicit
`assigned` duty until 21 days before it starts. Inside that deadline, cancellation
returns `409 shift_assignment_required`; the 30-minute grace applies only to normal
signups. Member responses expose `is_duty_assigned` and the current `can_cancel`.
After the deadline, replacements and swaps go through the accommodatiemanager.
Coordinators can still remove the person; removal clears the mode and pending
confirmation. Person merges and guardian relinking preserve the mode; an explicit
duty takes precedence over a regular signup.

Member cancellation stores `_shift_declined_{person_id}`, removes the assignment
mode and signup timestamp, discards its pending confirmation and reopens a full
shift. The planner schedules a replacement proposal after one minute and excludes
that person from automatic reassignment to the declined shift. See
[Volunteer planning proposals](/features/volunteer-planning/).

The coordinator's person search shows failed requests with an error and retry
button. A failed search is not displayed as an empty result.

The shift editor response includes `duty_assigned_person_ids` alongside `assigned_person_names`
so coordinators can distinguish the two kinds of assignment.

`assigned_persons` cannot be written through the generic REST route: it is REST-exposed,
but `prevent_direct_assignee_writes()` refuses any change to it, because that path skips
capacity, certificates, the write lock, the confirmation mail, the `vol` status flip,
and detaches template-managed shifts from their sjabloon.

### Retrospective attendance

Coordinators can use **Eerdere dienst opzoeken** on the management page to select a date
(`datum=YYYY-MM-DD`). `GET /rondo/v1/shifts/calendar?view=manage&from=…&to=…` includes
completed shifts; the member signup view still excludes them. Cancelled shifts stay excluded.
The shift editor exposes **Achteraf registreren** and labels the new helper accordingly.

`POST /rondo/v1/shifts/{id}/assignees` with `person_id` and `retroactive: true` requires
coordinator permission and access to that person. The shift must be published, have valid
start/end times, have ended, and have status `open`, `vol` or `voltooid`; otherwise the API
returns HTTP 409 `attendance_unavailable`. This historical operation bypasses capacity,
current VOG/IVA, pool and overlap requirements. It does not relax upcoming signup rules.
The candidate picker retains its active-member eligibility filter while skipping current
certificate/pool checks for finished shifts.

A new helper is added under the existing shift write lock, the shift becomes `voltooid`,
actor/time metadata and an `added` audit row are recorded, and obligation caches are
invalidated. Capacity, template linkage and customization metadata stay intact. No signup
timestamp, confirmation or assignment notification is created; the response includes
`retroactive: true`, `already_assigned`, counts and
`notification: { queued: false, reason: "retroactive" }`.

An existing assignee is left unchanged, including duty mode and no-show markers; retrying
does not duplicate the helper or audit row. Completed shifts with the new helper count in
obligation progress and [registered kantine staffing](/features/kantine-activity/#registered-staffing).
Shift responses expose `retroactive_person_ids` and `can_record_attendance`.

DELETE can remove a helper with `_shift_retroactive_at_` while the shift remains eligible
for historical recording. It removes that marker, appends a `removed` audit row, refreshes
obligation caches and returns `retroactive: true` without sending mail. The shift remains
completed. Original assignments on completed shifts retain the normal closed-shift guard.
The UI refreshes calendars, personal shifts, person shift history and Twelve activity after
historical additions/removals. This records helpers without claiming full attendance coverage.

## Notifications

`ShiftChangeNotification` sends an automatic change notice when an existing, published,
upcoming shift changes `dienst_type_id`, `start_datetime`, `end_datetime` or `notes` through
the native field layer. The notice includes both old and new details, keeps the volunteer's
assignment, and links to **Mijn inschrijftaken**. Capacity, assignment and status-only changes,
initial creation, completed shifts and past shifts do not trigger a change notice.

The `rondo_fields_saved_post` hook queues one event after the complete field update.
WordPress cron runs `rondo_send_shift_change_notification` after one minute. Each event is
stored in native post meta (`_shift_change_notice_{uuid}`), with recipient progress.
Failed deliveries retry after fifteen minutes; successful recipients are not resent.
Before sending, the service checks that the shift still matches the notice, remains upcoming
and active, and that the recipient is still assigned. Superseded and cancelled events are skipped.
Missing email addresses are recorded without sending. Existing cancellation notifications and
credit rules remain handled by the separate cancellation action.


`ShiftEmailScheduler` sends a batched confirmation ten minutes after signup (so three
quick claims produce one mail), with an iCal attachment; reminders at 14, 7 and 2 days;
cancellation notices; and a post-shift survey when the diensttype configures one.
Templates live on the `dienst_type`.

Post-shift mail can use an internal [Rondo survey](/features/surveys/) selected by
canonical `fields.survey_id` (an integer survey ID), or an external `survey_url`.
Send `0` or `null` for **Geen interne enquête** when creating a task type or clearing
its selection. Fractions, negative IDs and booleans return HTTP 400.
An internal selection takes precedence and must be open; it creates a personal invitation per shift/person.
The scheduler sends one day after the shift and skips no-shows. Successful delivery
records the invitation's sent state for survey reminders. With neither selection
nor URL, no survey mail is sent. The task-type picker lists open surveys for users
with `vrijwilligers`, survey-management or administrator access.

Reminder emails automatically append links to published `taakuitleg` entries whose canonical `dienst_types` relationship includes the task type. Links use the existing public `/uitleg/{slug}` pages and remain accessible without a Rondo login. Draft, password-protected and unrelated instructions are excluded. When no matching explanation exists, no empty section appears. Custom reminder text is preserved; survey and cancellation mail do not receive the instruction section. The task-type editor explains this automatic behavior.

Explicit duty assignments use `assignment_email_subject` and `assignment_email_body` under
canonical `fields`, editable in the task-type form's **Toewijzingsmail** section. Variables:
`{naam}`, `{dienst}`, `{datum}`, `{tijd}`, `{eindtijd}`, `{medevrijwilligers}`. Empty values use the
registry defaults, which explain the member's responsibility, arranging cover or a swap, notifying
the accommodatiemanager, and the absence of self-cancellation. Content is rendered as escaped
plain text inside the shared branded email template.

Assignment mail resolves `{medevrijwilligers}` at delivery time, after publication
or later changes. If other assignees remain and a custom body omits the variable,
Rondo appends their names once. Removed companions and their contact details are
not included. The [planner](/features/volunteer-planning/#candidate-selection) can
prefer teammates when it chooses eligible candidates.

Duty notices use the same ten-minute queue but send one email per duty, including its calendar
attachment, so each task type can supply its own wording. Ordinary signups remain combined in
one separate confirmation. Failed notices remain queued for retry; successful notices and removed
or cancelled assignments leave the queue. This prevents a mixed signup/assignment batch from
sending the wrong template or resending its successful part.

The **Mijn inschrijftaken** tab also links to
`GET /rondo/v1/my-shifts/calendar`. This authenticated endpoint downloads
`mijn-inschrijftaken.ics` with every active or completed assignment for the linked person;
cancelled shifts are omitted. It reuses the signup-confirmation calendar builder, including
`Europe/Amsterdam`, stable per-person event UIDs, and a description and URL back to
`/vrijwillig` in every event.

The personal navigation link opens `/vrijwillig?tab=mine`. That view requests only
`GET /rondo/v1/my-shifts`; the much larger signup calendar request is enabled when the member
opens **Beschikbaar**. The diensttype filter on the personal tab is derived from the member's own
shift response so it does not depend on loading the full calendar.

## Obligation credit

`VolunteerObligationCalculator` reads `assigned_persons` directly and does not care who
wrote it, so a coordinator-made assignment counts exactly like a self-signup. Any
mutation must call `VolunteerObligationCalculator::invalidate_cache()`.

## People list obligation progress

Since 35.87.0, Relaties offers an **Inschrijftaken** filter and optional status,
Ingepland, Afgerond, and Vereist columns for the current sports season. Selecting
a status temporarily shows these columns next to the person's name, without
changing stored column preferences. The CSV export uses the same filter and includes
exactly the visible columns in their current order. Hidden progress columns are
omitted even when progress data was fetched for a filter.

Access requires the explicit `rondo_bestuur` or `rondo_vrijwilligers` role. The
`can_view_people_shift_progress` current-user flag controls the UI, and
`PeopleShiftProgress::can_view()` also guards the API and available-column metadata.
An administrator or IVA approver without either role does not receive this feature.
Other people-list access rules and filters continue to apply.

`GET /rondo/v1/people/filtered` accepts `include_shift_progress=true` and/or
`shift_status=not_started|insufficient|planned|completed|exempt`. Requesting either
without an authorized role returns HTTP 403. Ordinary list requests omit the
summary entirely. Authorized responses include `shift_season` and each returned
person's `shift_progress` (`required`, `completed`, `planned`, `family`, `status`),
or null when the person carries no obligation.

`PeopleShiftProgress` batches the existing eligibility, obligation calculator,
and exemption resolver. Family duties appear for responsible adults, not their
youth children; both parents see the shared counts, marked “Inclusief gezin”.
These are obligation counts, not independent personal attendance totals: do not
sum family rows to calculate a club total. Exempt duties are excluded from counts;
fully exempt people display “Vrijgesteld” and dashes. People without a duty display
“Geen verplichting” and dashes and do not appear in the five status filters.

- `not_started`: an active duty, with no completed credit or planned assignment.
- `insufficient`: some completed credit or planned work, but an active duty is still
  underbooked.
- `planned`: every active duty is covered by completed credit plus future bookings,
  with some work still to complete.
- `completed`: every active duty has enough completed credit.
- `exempt`: all of the person's duties are exempt.

Coverage is capped separately per duty so surplus on a personal obligation cannot
hide an outstanding family duty. Existing season, no-show, cancellation-credit,
and player-before-family attribution rules remain the source of truth. “Afgerond”
includes credit for late club cancellations. Filters are applied before pagination
and total calculation; only the resulting page receives full person data.

## Weekly recruitment mail scheduling

`WeekendVolunteerMail` schedules a digest every Sunday at 19:00 Europe/Amsterdam,
anchored on 20 September 2026. It includes suitable open shifts on all days of the
next five complete Monday–Sunday weeks. The 25 October round therefore covers
26 October through 29 November. Local calendar dates preserve the window across
DST changes. The subject and introduction show the full date range; shifts are
grouped by day. See [weekly recruitment mail](/features/email-delivery/#weekly-volunteer-recruitment-email)
for recipient eligibility, the coordinator overview, status, batching and recovery.

Its `init` registration and `rondo_weekend_volunteer_mail` callback both accept
zero WordPress hook arguments. The optional `DateTimeImmutable` parameter on the
underlying methods is a test clock, not a hook argument: WordPress can pass an
empty string for an action invoked without arguments, otherwise causing a fatal
type error.

## Outstanding-duty assignment overview

`/vrijwilligers/indelen` (Nog in te delen) is a private worklist for the current
sports season. It requires both volunteer-management access and the existing
people-progress audience: an explicit `rondo_bestuur` or `rondo_vrijwilligers`
role. An administrator-only or IVA-approver-only account does not gain access.
Navigation, page protection and REST permissions use that same restriction.

Each row represents one player or one family obligation. Families appear once,
with the responsible adults as assignment candidates. Every person in a unit
must be visible to the current user. Exempt units and units whose completed plus
planned duties already cover the requirement are omitted. Counts use the existing
obligation calculator, including cancellation credits and player-before-family
attribution; assigning a playing parent can therefore satisfy their own duty first.

Defaults are **0 diensten afgerond** and **Nog niets ingepland**. Coordinators can
select exactly one completed duty, all completion counts, and with/without planned
duties, search by member, parent or child name and page through the results.
Search checks every accessible person in the household, ignoring case and accents,
while the row still lists only responsible adults. **Alle aantallen** changes the
completed-count filter; exempt and fully planned/completed obligations remain excluded.
The view shows required, completed, planned and still-needed counts. There is no export.

**Dienst toewijzen** expands an inline form. Choose the responsible adult, date
range (up to 90 days) and an available shift. The options omit closed/full shifts,
existing assignments and shifts blocked by certificate or pool requirements.
The final confirmation names the person, shift and time and explains the duty and
automatic email. Missing email addresses produce an explicit manual-contact notice.

### Private assignment API

- `GET /rondo/v1/volunteer-assignments`: `completed=0|1|all`,
  `planning=none|planned|all`, `search`, `page` and `per_page` (1–50, default 25).
  Returns `season`, `rows`, `total`, `total_pages`. Rows contain an opaque HMAC
  `unit_id`, kind, responsible-person names/IDs and email availability, plus counts.
  No contact addresses, raw household keys or other shift participants are returned.
- `GET /rondo/v1/volunteer-assignments/shifts`: `unit_id`, `person_id`,
  `from=YYYY-MM-DD`, `to=YYYY-MM-DD`. Returns published eligible future shifts
  in the current season, with type label, times and remaining capacity.
- `POST /rondo/v1/volunteer-assignments`: `unit_id`, `person_id`, `shift_id`.
  Rechecks the outstanding obligation and responsible person, then delegates to
  the existing shift-assignee endpoint with `assignment_mode=assigned`. Existing
  capacity locking, certificate checks, overlap rejection, audit and delayed
  responsibility-email queue remain authoritative. Stale units return HTTP 409.

Reads return `Cache-Control: private, no-store`. The service worker uses
`NetworkOnly` for these routes. The client removes inactive query data and never
retries assignment writes automatically; success refreshes the worklist and people
progress. This page creates explicit assignments, not automatic bulk allocation.
