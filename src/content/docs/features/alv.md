---
title: "ALV voting and member publications"
---

Rondo Club provides an ALV workspace at `/alv`, meeting details at `/alv/:id`, document pages at
`/alv/:id/pagina/:pageId`, and a secretary workspace at `/alv/:id/secretaris`.
When exactly one meeting starts in the future, `/alv` opens it directly. Use
`/alv?weergave=overzicht` for the meeting list, including past meetings.
`Rondo\Alv\Alv` is initialized by `rondo_init()`; `Rondo\Alv\Publications` handles the
WordPress document tree and protected PDF downloads. The React screen is `src/pages/Alv/Alv.jsx`.

## Access and eligibility

The REST route requires a signed-in, approved account. Voting requires that account's
`rondo_linked_person_id` to reference a published `person` whose `type_lid` is `bondslid` or
`verenigingslid`, with `former_member` false and inclusive `lid_sinds`/`lid_tot` dates covering
today in the WordPress timezone. Empty membership dates impose no boundary. A parent account
does not acquire a child's vote through the parent relationship.

The API returns independent `rights` flags:

| Flag | Source | Scope |
|---|---|---|
| `manage` | Board access or `rondo_alv_manage` | Create/reschedule meetings, manage questions, inspect roster and results |
| `edit` | Board access or `rondo_alv_edit` | Edit the original per-page publication workflow |
| `approve` | `rondo_alv_approve` | Approve/return original per-page drafts |
| `publish` | `rondo_alv_publish` | Publish original per-page drafts |
| `secretary` | `rondo_alv_secretary` | Aggregate voting totals, attendance, guests and participation overview |

These section capabilities do not grant general person access. WordPress ALV-page administration,
whole-tree approval/publication, saved-draft previews, and draft PDF downloads require
`manage_options`; the per-page section rights alone do not authorize that workflow.
Members receive the published document tree only while currently eligible as members; a frozen
voter roster alone does not grant access to member documents or PDFs.

## Meeting and voting lifecycle

Create a meeting with a title and future start time in the WordPress timezone. Before its start,
management can reschedule it to another future time. The roster shown before the start is provisional.
At or after the start, the service freezes membership for the meeting date and closes open questions.
A scheduled `rondo_alv_start` event triggers this work; REST requests and hooks before membership
metadata changes, person saves and deletions also freeze due meetings. A freeze failure blocks those
person changes. Vote acceptance independently checks the current time, so delayed cron does not
extend online voting. Frozen meetings cannot be rescheduled.

Questions have a UUID, ordered answer options, a secret/open flag, a revision UUID, and a
`draft`, `open` or `closed` state. Supply 2–30 distinct, non-empty options, one per line.

- Publishing the whole ALV before its start opens all draft questions together. There is no separate
  REST action to open or close an individual question. Publishing after the start does not open drafts.
- Questions may be edited while draft, or while open before the start, only with zero participation.
  Edits require the current revision and generate a new one. An open question with zero votes can
  return to draft before the start; this also changes its revision. Only drafts can be deleted.
- Management can move questions up/down without changing question IDs, revisions, or recorded votes.
  The stored order drives management, embedded voting, and the voting dialog.
- A vote carries the question revision and a zero-based answer index. A stale revision returns 409;
  refresh the question and ask the member to choose again. Existing participation returns
  `{ "received": true }` without replacing the vote.

Members select an answer and submit it with **Stem uitbrengen**; there is no additional confirmation
popup. Submission is disabled until an answer is selected and while a request is pending. The
**Stemmen** dialog always presents the first unanswered open question and shows received-vote
progress. **Stem uitbrengen en doorgaan** submits the vote; the final question uses
**Stem uitbrengen en afronden**. The dialog advances only when refreshed server data confirms the
vote. Answer choices are disabled during submission. Closing and reopening resumes at the first
unanswered question. Previous/next controls are available only in the read-only member preview.
Question details refresh every ten seconds, and mutations invalidate the ALV queries.

Place voting controls in saved WordPress document content with these markers, interpreted by the
React publication renderer:

| Marker | Rendered control |
|---|---|
| `[alv_stemknop]` | **Stemmen** button opening the voting dialog |
| `[alv_stemknop tekst="Stem nu"]` | The same button with a custom label |
| `[alv_stemmingen]` | Embedded voting questions |

Multiple markers are supported. If the current document has no `alv_stemknop` marker, an available
voting button appears above its content. The button requires open questions the member can vote on.
The published-member preview also exposes open questions through the button and dialog, with
read-only answer options and **Voorbeeld** progress instead of vote submission.

Management sees turnout and aggregate totals for both open and secret questions while voting is
open (**Tussenstand**) and after closure (**Uitslag**). Only closed, non-secret questions expose
individual names and choices to management. Secret votes store participation separately from
anonymous ballot rows; secretary participation records never expose an individual answer.

## WordPress documents and publication snapshots

Use **ALV-pagina’s** in WordPress to initialize the meeting's page structure from existing ALV drafts.
This creates a root and hierarchical `rondo_alv_page` posts. Edit saved WordPress pages, their parents,
and `menu_order`; all draft/pending/private/published posts in the meeting subtree participate in the
snapshot. The root must exist and have no parent. Other meeting roots are excluded from traversal.

Choose a visible front page, adjust visibility in the document tree, and attach PDFs as needed.
At least one page must remain visible. Hidden pages remain in the snapshot/API response; hiding a
navigation entry is not a confidentiality boundary. Visible descendants of hidden pages move up in
the displayed hierarchy.

Approve the whole structure, then publish it. Approval records a SHA-256 fingerprint plus actor and
time; publication checks the supplied fingerprint and approved hash against the current snapshot.
A changed snapshot must be reviewed again. Members keep seeing the last published snapshot until
another whole-tree publication succeeds. Administrators see saved drafts by default and can select
**Bekijk gepubliceerde versie** (`?weergave=leden`) for a focused preview without management controls.

Documents use links in their content for navigation instead of an automatic document menu. Document
subpages provide **Terug naar de agenda**, and internal ALV links retain `weergave=leden` in the
published preview. Attachments are not automatically listed below the content; include the protected
PDF links in the document itself.

HTML is sanitized with `wp_kses_post()`. PDF uploads are limited to 5 MiB, must have a `.pdf` extension
and start with `%PDF-`. They are private `rondo_alv_pdf` posts with base64 data in `_rondo_alv_pdf`
meta and a meeting reference in `_rondo_alv_meeting`, rather than public uploads.
Downloads use `wp-admin/admin-post.php?action=rondo_alv_pdf&meeting=<id>&pdf=<id>`. Administrators
can download drafts; other users must be signed-in current members and the PDF ID must occur in
that meeting's live snapshot. Invalid or unauthorized downloads return 404. Responses use
`Cache-Control: private, no-store`, PDF content type, inline disposition for browser viewing and `nosniff`.

Uploading a matching kascommissie report or using **Oude PDF-links vervangen door afgeschermde links**
persists replacement of the supported legacy report link in the saved WordPress content. This is a
specific compatibility replacement, not a general external-link importer. Republish to update the
member snapshot.

Before WordPress initialization, the original page API supports versioned HTML drafts, submission,
approval/return and publication. It retains previous versions and a separate published copy; a
manager can include totals from a closed question when saving a page. Initialization copies current
page content and any saved result into WordPress pages. Once a publication root exists, those page
mutation actions are rejected: edit and publish in WordPress instead.

## Secretary workspace

The secretary view combines the roster, attendance records and people who already voted. It supports
name search, an attendance filter, per-question participation, and adding/removing other attendees
as named guests. Presence and participation are separate: marking someone present or adding a guest
does not grant a vote. Attendance records contain actor/time; guests use UUIDs. The response contains
participation IDs but no selected answers.

Above the attendance register, **Tussenstand** lists every open or closed question, counts per answer
and their sum, including secret questions. These are aggregate results independent of individual
participation. `secretary.results` contains `id`, `title`, `options` and `totals` in answer order;
`totals` is `null` when the result could not be read, and the UI shows **Tussenstand niet beschikbaar**.

## Storage and concurrency

ALV uses three custom InnoDB tables, installed lazily on an authorized ALV REST request through
`dbDelta()`. The `rondo_alv_schema` option is set to `1` only after the table engines are verified.
Table names use the configured WordPress database prefix:

| Suffix | Stored data |
|---|---|
| `rondo_alv_meetings` | ID, Unix start timestamp, frozen flag, JSON document with questions, roster, attendance, guests and publication snapshots |
| `rondo_alv_participation` | Meeting/question/person primary key; selected index for open votes, NULL for secret votes |
| `rondo_alv_ballots` | UUID primary key, meeting/question and selected index; no person ID |

Mutations use a transaction and `SELECT ... FOR UPDATE` on the meeting row. Participation and secret
ballot insertion happen inside that transaction; a failure rolls back. The participation primary key
allows one vote per person/question across linked accounts and retries. Preserve these tables along
with WordPress posts, metadata and options in database backups.

## REST contract

All routes below are relative to `/wp-json/rondo/v1`. Browser clients use the WordPress REST nonce.
All ALV responses are private and non-cacheable.

| Method and route | Behavior |
|---|---|
| `GET /alv` | Accessible meetings (`id`, `title`, Unix `starts`), `rights`, WordPress `timezone` |
| `GET /alv/<id>` | Same envelope with one meeting's permitted detail |
| `POST /alv` | Create with `title` and `starts` (`YYYY-MM-DDTHH:mm` in WordPress timezone) |
| `POST /alv/<id>` | Dispatch one scalar-field JSON action from the table below |

| Action | Payload fields besides `action` |
|---|---|
| `reschedule` | `starts` |
| `question` | `title`, newline-separated `options`, `secret` |
| `edit_question` | `question`, `version` (current revision), `title`, `options`, `secret` |
| `move_question` | `question`, `direction` (`up` or `down`) |
| `draft_question`, `delete_question` | `question` |
| `vote` | `question`, `version` (current revision), `choice` (zero-based integer) |
| `attendance` | `person`, `present` |
| `guest_add` / `guest_remove` | `title` (name) / `person` (guest UUID) |
| `save_page` (before WordPress initialization) | `page` (empty for new), `version`, `title`, `html`, optional `result_question` |
| `submit`, `approve`, `return`, `publish` (original per-page workflow) | `page`, `version` |

Detail includes `eligible`, `questions`, original `pages`, published `tree`, `draft_tree`,
`draft_front`, `published_front`, `admin_pages_url`, `wordpress_pages`, and `frozen`.
Management additionally receives `roster` and question-level `turnout` plus `totals` for open and
closed questions; closed non-secret questions also include `open_votes`. Secretary permission adds
`secretary` with `results`, `questions`, `people`, and `guests`. Unauthorized sections are omitted or empty; do not infer authorization
from navigation visibility. Malformed requests return 400, denied actions 403, missing records 404,
state/version conflicts 409, and storage/unavailable-service failures 503.
