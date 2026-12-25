---
title: "REST API"
---


This document describes all REST API endpoints available in Rondo Club, including both WordPress standard endpoints and custom endpoints.

## ALV voting and publications

`GET` and `POST /rondo/v1/alv` and `/rondo/v1/alv/<id>` serve the ALV workspace.
See [ALV voting and member publications](/features/alv/#rest-contract) for actions, eligibility,
version checks, document snapshots and protected PDFs.

## Events and ticket sales

See [Events and Ticket Sales](/features/ticket-sales/#rest-contract) for event management, public checkout, cashier operations, station scans/recovery, refunds and account-scoped purchases.

## Authentication

Authenticated application routes use a WordPress session with REST nonce. Routes explicitly documented as public have separate access rules.

## Browser diagnostics transport

`POST /rondo/v1/diagnostics` is a public, same-origin ingestion endpoint for the configured React GlitchTip project. It reads no club records and does not require a login nonce. It accepts one validated error/transaction envelope up to 65,536 bytes, requires an exact site `Origin`, and rejects cross-site requests. Soft transient budgets limit forwarding to 20 requests per IP per minute and 2,000 per UTC day.

Success returns empty HTTP 204 with `Cache-Control: no-store`. Invalid origin returns 403; malformed content 400; oversized content 413; exhausted budget 429; upstream failure 502; disabled/unavailable transport 503. Browser credentials are not forwarded. See [Same-origin browser diagnostics](/architecture/error-monitoring/#same-origin-browser-diagnostics) for the fixed destination, backoff headers and disable switches.

## Bank accounts and match compensation

Approved authenticated users use the separately permission-filtered [bank-account routes](/features/bank-accounts/#rest-api) for their own linked person or financial management of a visible person. [Match-compensation routes](/features/match-compensation/#rest-api-and-retry-contracts) cover configured-team registration, dated person agreements, financial month preview/closing, private XLSX/SEPA exports, route-specific external processing and corrections. Agreement reads and writes require financial management; generic person writes cannot replace them. Neither module expands generic person/team access.

## Club directory and role classifications

The protected [club address book](/features/club-directory/#wordpress-api-and-cache)
provides `GET /rondo/v1/external-clubs` and `GET /rondo/v1/external-clubs/{id}`
for users with team or match-affairs access.
[Role classifications](/features/role-engagements/#rest-contract) use
`PATCH /rondo/v1/people/{person_id}/role-engagements` and a current version;
generic person field writes cannot replace them.

## Tournament registrations

Tournament endpoints are authenticated and use domain permissions rather than generic post-type
access. Managers are administrators or users with the current work-history role
`Coördinator toernooien`; entry access is additionally scoped to its assigned staff accounts.

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/rondo/v1/tournaments` | Manager | List tournament editions and totals |
| `POST` | `/rondo/v1/tournaments` | Manager | Create a draft edition |
| `GET`, `PATCH`, `DELETE` | `/rondo/v1/tournaments/{id}` | Manager | Read an edition, edit allowed draft or published fields with `version`, or trash it and its entries |
| `GET` | `/rondo/v1/tournaments/assignment-options` | Manager | List eligible teams and current staff accounts |
| `POST` | `/rondo/v1/tournaments/{id}/registration-reminder/preview` | Manager | Review outstanding entries, recipients and message; no send |
| `POST` | `/rondo/v1/tournaments/{id}/registration-reminder/send` | Manager | Send once using the reviewed, manager-bound token |
| `POST` | `/rondo/v1/tournaments/{id}/publish` | Manager | Create shared entries and send invitations |
| `PATCH` | `/rondo/v1/tournaments/{id}/deadline` | Manager | Extend the internal deadline |
| `PATCH` | `/rondo/v1/tournaments/{id}/external-status` | Manager | Store external submission progress |
| `PATCH` | `/rondo/v1/tournaments/{id}/status` | Manager | Close or archive a tournament |
| `GET` | `/rondo/v1/tournaments/{id}/entries` | Manager | Read the team-level progress overview |
| `GET` | `/rondo/v1/tournaments/{id}/export.csv` | Manager | Download the operational CSV export |
| `GET` | `/rondo/v1/tournaments/{id}/export.pdf` | Manager | Download the print-friendly PDF export |
| `POST` | `/rondo/v1/tournaments/{id}/program` | Manager | Save, preview or send the programme |
| `POST` | `/rondo/v1/tournaments/{id}/change-notification` | Manager | Send one saved published change to its current recipient preview |
| `GET` | `/rondo/v1/tournament-entries/mine` | Signed-in user | List assigned entries |
| `GET` | `/rondo/v1/tournament-entries/{id}` | Assignee or manager | Read one shared entry |
| `PATCH` | `/rondo/v1/tournament-entries/{id}/draft` | Assignee | Save contact and tournament-team draft data |
| `POST` | `/rondo/v1/tournament-entries/{id}/submit` | Assignee | Confirm a positive registration |
| `POST` | `/rondo/v1/tournament-entries/{id}/additions` | Assignee | Add separately payable teams before the deadline; current version and UUID-v4 request ID required |
| `PATCH` | `/rondo/v1/tournament-entries/{id}/assignees` | Manager | Synchronize or redistribute current team staff with `user_ids` and `version` |
| `POST` | `/rondo/v1/tournament-entries/{id}/payment-reminder` | Manager | Send a manual reminder for an open payment |
| `POST` | `/rondo/v1/tournament-entries/{id}/reopen` | Manager | Cancel an unpaid invoice and reopen a registration without supplements |
| `PATCH` | `/rondo/v1/tournament-entries/{id}/planner-note` | Manager | Update the private operational note |

Draft and submit writes require the current `version`. A stale version returns HTTP 409 with the
current entry in the error data. Contact selection uses `contact_person_id`, which must identify a
Rondo person linked to one of the assigned staff accounts. Confirmation requires at least one
tournament team, a positive player count per team, and complete email and mobile details on that
person. See
[Tournament registrations](/features/tournament-registrations/) for the data model and workflow.

Assignee updates also require the current entry `version` and at least one current, team-linked staff
account with an active Rondo account. The response includes `assignment_update` counts for added and
removed staff and invitation delivery. Removing an assignee revokes access immediately; submitted
contact and invoice snapshots are never rewritten.

Entry responses include `contact_candidates` for the assigned Rondo people. Submitted responses
also include `invoice_id`, `payment_state`, `payment_url`, and `paid_at`. The payment URL is returned
only while the linked invoice is payable. Mollie-confirmed paid invoices return `payment_state=paid`
without the old checkout URL; failed link creation is retried automatically through WordPress cron.

Tournament detail responses contain overall and per-age-group totals, lifecycle and external status,
programme state and private activity history. `POST .../program` accepts `action=save`, `preview` or
`send`, plus `program_message`, `program_url` and an optional PDF upload. Upload the PDF as the actual
`program_file` part of `multipart/form-data` (maximum 10 MB); a JSON-serialized file without an
upload returns HTTP 400 `rondo_tournament_program_upload_invalid` before saving or sending.
See [programme uploads and participant display](/features/tournament-registrations/#programme-uploads-and-participant-display).
Preview and send return deduplicated recipients
and invalid addresses; send also returns the send timestamp and success/failure counts.

**Headers:**
```
X-WP-Nonce: {nonce_value}
```

The nonce is automatically injected by the frontend via `window.rondoConfig.nonce`.
An HTTP 403 `rest_cookie_invalid_nonce` can trigger one same-account refresh through
the authenticated AJAX action `rondo_rest_session`. See
[REST session recovery](/architecture/frontend/#rest-session-recovery) for the
cookie, concurrency and write-replay safeguards.

## Twelve revenue reports

See [Twelve revenue reports](/integrations/twelve/) for response fields and billing rules. The [Twelve sync pipeline](/sync/pipeline-twelve/) imports browser exports. The former PDF import commands are retired.

All routes below are relative to `/wp-json/rondo/v1/twelve` and require an approved user.

| Method | Route | Additional access |
| --- | --- | --- |
| GET | `/reports`, `/summary`, `/categories`, `/products`, `/vat`, `/businessclub` | `kassaomzet` |
| GET | `/activity`, `/no-sales`, `/product-groups`, `/schedule`, `/billing` | `kassaomzet` |
| POST | `/billing` | `kassaomzet` and finance management |
| POST | `/import`, `/schedule` | `manage_options` |
| GET, POST | `/sync` | `kassaomzet` and `manage_options` |
| POST | `/product-groups` | `kassaomzet` and `manage_options` |

## Laposta newsletter drafts

The [newsletter guide](/features/newsletters/) describes draft review, export and recovery. Approved users need `communicatie` access. Reading or changing settings and updating signing profiles also require `manage_options`. Item actions require a published planning item with the active newsletter channel.

After export, send a test with `POST /wp-json/rondo/v1/communications/{id}/newsletter/testmail`. Supply one `email` and the current `revision`. An invalid email returns 400. A stale revision or externally changed campaign returns 409. Reload and review the draft before trying again. A test does not send to the campaign audience.

## API Namespaces

Rondo Club uses two API namespaces:

| Namespace | Purpose |
|-----------|---------|
| `/wp/v2/` | Standard WordPress REST API for CRUD operations on post types |
| `/rondo/v1/` | Custom endpoints for dashboard, search, and specialized operations |
| `/wp-abilities/v1/` | Typed, discoverable reads and domain writes for REST, MCP, and AI clients; see [Abilities API](./abilities/) |

---

## Standard WordPress Endpoints (`/wp/v2/`)

These endpoints are provided by WordPress with access control applied:

### People

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/wp/v2/people` | List all accessible people |
| GET | `/wp/v2/people/{id}` | Get single person |
| POST | `/wp/v2/people` | Create new person |
| PUT | `/wp/v2/people/{id}` | Update person |
| DELETE | `/wp/v2/people/{id}` | Delete person |

### Teams

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/wp/v2/teams` | List all accessible teams |
| GET | `/wp/v2/teams/{id}` | Get single team |
| POST | `/wp/v2/teams` | Create new team |
| PUT | `/wp/v2/teams/{id}` | Update team |
| DELETE | `/wp/v2/teams/{id}` | Delete team |

### Taxonomies

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/wp/v2/relationship_type` | List relationship types |
| GET | `/wp/v2/seizoen` | List seasons (for discipline cases) |

---

## Custom Endpoints (`/rondo/v1/`)

These endpoints provide specialized functionality beyond basic CRUD operations.

### Dashboard

**GET** `/rondo/v1/dashboard`

Returns summary statistics and recent activity for the dashboard.

Coordinators and match secretaries use the separate [role-based dashboard](/features/role-dashboard/)
workspace, match-programme and layout endpoints. These check their own role and
record permissions on every request.

**Permission:** Logged in users only

The response is cached for 15 minutes per user. Cache keys include the site-wide
`rondo_dashboard_cache_generation` option. Saving a person, team, committee, todo,
feedback item, or discipline case advances that generation, so the next request
recomputes immediately even when WordPress uses a persistent object cache. Do not
invalidate dashboard caches by deleting transient rows directly.

`DashboardPeople` supplies small, cacheable WordPress ID queries that honor current
person visibility. The counts include published people whose `former_member`
value is missing, empty or zero. Recent contacts contain the latest approved
`rondo_activity` per visible active person, ordered by `activity_date`. Dashboard
and reminder queries reuse the active-person set. `DashboardQueriesTest` checks
the counts, visibility, metadata changes and contact ordering.

**Response:**
```json
{
  "stats": {
    "total_people": 150,
    "total_teams": 45
  },
  "recent_people": [
    {
      "id": 123,
      "name": "John Doe",
      "first_name": "John",
      "infix": "",
      "last_name": "Doe",
      "thumbnail": "https://...",
      "is_favorite": true
    }
  ],
  "upcoming_reminders": [
    {
      "id": 456,
      "title": "John Doe's Birthday",
      "date_value": "2025-01-15",
      "days_until": 5,
      "is_recurring": true
    }
  ],
  "favorites": [...]
}
```

---

### Version

**GET** `/rondo/v1/version`

Returns the current theme version and deployed build timestamp for PWA update detection. Responses send `Cache-Control: no-store, private`.

**Permission:** Public (no authentication required)

**Response:**
```json
{
  "version": "35.156.1",
  "buildTime": "2026-10-29T13:12:40+00:00"
}
```

`buildTime` comes from the production manifest modification time and is `null` when that manifest is absent. The frontend adds a unique `_t` query parameter to bypass older worker caches and compares this value with the loaded page. Only a confirmed different build shows the update prompt; a waiting worker alone does not. See [version checks](/architecture/frontend/#version-checks-and-explicit-updates).

---

### Global Search

**GET** `/rondo/v1/search`

Search across people and teams. Team names and searchable fields accept straight,
curly, acute and backtick apostrophe variants, retaining identity and access rules.

People matches include:
- first name, infix, last name
- general post search/title
- searchable custom fields
- KNVB ID (`knvb-id` and `custom_knvb-id`)
- fragments containing `@` in `email_1` or `email_2`

People results must match the search and fall within the caller's permitted
scope. [Person access rules](/features/access-control/#coordinator-access-by-age-group-or-team)

**Permission:** Logged in users only

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | string | Yes | Search query (minimum 2 characters) |

**Response:**
```json
{
  "people": [
    { "id": 1, "name": "John Doe", "thumbnail": "...", "is_favorite": true }
  ],
  "teams": [
    { "id": 2, "name": "Acme Corp", "thumbnail": "...", "website": "https://..." }
  ]
}
```

---

### Sportlink Individual Sync

**POST** `/rondo/v1/sportlink/sync-individual`

Start a single-member Sportlink sync for one KNVB ID.

**Permission:** `manage_options` (admin) **or** `toegangscontrole` capability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `knvb_id` | string | Yes | KNVB member ID to sync |

**Response:**
Returns the proxied response from the sync service, optionally including immediate capability-sync output for the linked person/user.

---

### Upcoming Reminders

**GET** `/rondo/v1/reminders`

Get upcoming birthdays for people the caller can view. The endpoint checks each
result with `AccessControl::can_view_person()`. If no matching birthdays are
visible, it returns an empty array.

**Permission:** Logged in users only

**Parameters:**

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `days_ahead` | int | 30 | Number of days to look ahead (1-365) |

**Response:**
```json
[
  {
    "id": 123,
    "title": "John Doe",
    "date_value": "1990-01-20",
    "next_occurrence": "2025-01-20",
    "days_until": 10,
    "is_recurring": true,
    "year_unknown": false,
    "related_people": [
      { "id": 123, "name": "John Doe", "thumbnail": "..." }
    ]
  }
]
```

Birthdays are generated from the `birthdate` field on person records.

---

### People by Team

**GET** `/rondo/v1/teams/{team_id}/people`

Get all people who work or worked at a team.

**Permission:** Must have access to the team

**Response:**
```json
{
  "current": [
    {
      "id": 1,
      "name": "John Doe",
      "thumbnail": "...",
      "job_title": "CEO",
      "start_date": "2020-01-15",
      "end_date": ""
    }
  ],
  "former": [
    {
      "id": 2,
      "name": "Jane Smith",
      "thumbnail": "...",
      "job_title": "CTO",
      "start_date": "2018-03-01",
      "end_date": "2023-06-30"
    }
  ]
}
```

---

### Navigation counters

**GET** `/rondo/v1/dashboard/navigation`

Approved users receive only `total_people`, `total_teams`, `total_commissies`, `open_todos_count`, `open_feedback_count`, `vog_counts` and `discipline_case_count`. Pass `vog=1` or `discipline=1` to request those optional counters; without the flag or the corresponding capability their value is `null`. The response has `Cache-Control: no-store, private` and contains no lists or personal settings.

### Discipline read models

**GET** `/rondo/v1/discipline-cases` requires `fairplay`. Optional `person_id` and `seizoen` are positive integer IDs. The person filter is applied before pagination, and an inaccessible person returns 403. The result is a flat array containing every matching case, fetched internally in pages of 100 with deterministic date/ID ordering. List rows contain `id`, `fields` and a permission-filtered `discipline_person` summary; person-specific reads omit that summary. The underlying `/wp/v2/discipline-cases` collection remains available; `discipline_person` there is opt-in through `_fields` for Fairplay viewers.

**GET** `/rondo/v1/discipline-cases/uninvoiced-count` requires financial read access and returns `{ "count": 0 }` for billable, uninvoiced cases in the current discipline season (all seasons if unset). Invoiced cases, charging exceptions and non-charged zero-fee cases are excluded. Both routes return private, no-store responses. See [read-model cache boundaries](/architecture/read-models/).

### Filtered People

**GET** `/rondo/v1/people/filtered`

Returns paginated people with server-side filtering and sorting for the `/people` list.

**Authentication:** Required (approved user)

**Useful query params:**

- `page`, `per_page`
- `list_columns` (comma-separated visible column IDs; projects native fields and compound-column dependencies while retaining field permissions; omit for the full response)
- `orderby`, `order`
- `birth_year_from`, `birth_year_to`
- `birth_month` (1-12, filters people by birthday month)
- `person_type` (`member` for members, parents, and legacy records; `contact` for explicitly marked external contacts)
- `exclude_companies` (default `false`; Relaties passes `true` to omit company-only records before counting and pagination)
- `is_sponsor` (`1` for active sponsors, `0` for people without the sponsor role; overlaps either person type)
- `knvb_bekend` (`1` when `knvb_id` has a value, `0` when it does not)
- `is_parent` (`1` for people with a current `child` relationship to a published, non-former person)
- `is_businessclub_member` (`1` for active sponsors with the `businessclub` pass variant, `0` for everyone else)
- `include_former` (`1` to include former members)
- `lid_tot_future` (`1` to show members with a future `lid-tot` date)
- `spelend_lid` (`1` = playing members — `spelactiviteit` set and not `-`; `0` = non-playing members)

When `list_columns` includes `team` without explicitly requesting `work_history`, the response resolves `team_id` from the primary team or first current history team and omits the history payload. `characteristics` is calculated when requested; `type_lid` alone retains the sponsor characteristic. The frontend waits for saved column preferences before requesting rows. See [scoped read models](/architecture/read-models/) for page-cache eligibility.

**Response:**
```json
{
  "people": [
    {
      "id": 123,
      "characteristics": {
        "playing_member": true,
        "knvb_known": true,
        "parent": true,
        "volunteer": true,
        "sponsor": false,
        "contact": false
      }
    }
  ],
  "total": 0,
  "page": 1,
  "total_pages": 0
}
```

---

### People Filter Options

**GET** `/rondo/v1/people/filter-options`

Returns available filter options for the People list with counts. Options are derived dynamically from database values.

**Authentication:** Required (authenticated user)

**Response:**
```json
{
  "total": 523,
  "age_groups": [
    { "value": "Onder 6", "count": 12 },
    { "value": "Onder 7", "count": 18 },
    { "value": "Onder 8", "count": 24 },
    { "value": "Onder 9", "count": 31 },
    { "value": "Onder 9 Meiden", "count": 15 },
    { "value": "Onder 10", "count": 28 },
    { "value": "Onder 11", "count": 35 },
    { "value": "Onder 11 Meiden", "count": 18 },
    { "value": "Onder 12", "count": 42 },
    { "value": "Onder 13", "count": 38 },
    { "value": "Onder 13 Meiden", "count": 19 },
    { "value": "Onder 14", "count": 45 },
    { "value": "Onder 15", "count": 41 },
    { "value": "Onder 15 Meiden", "count": 22 },
    { "value": "Onder 16", "count": 39 },
    { "value": "Onder 17", "count": 36 },
    { "value": "Onder 17 Meiden", "count": 20 },
    { "value": "Onder 18", "count": 33 },
    { "value": "Onder 19", "count": 29 },
    { "value": "Senioren", "count": 87 },
    { "value": "Senioren Vrouwen", "count": 34 }
  ],
  "member_types": [
    { "value": "Junior", "count": 142 },
    { "value": "Senior", "count": 287 },
    { "value": "Donateur", "count": 51 },
    { "value": "Lid van Verdienste", "count": 8 }
  ]
}
```

**Notes:**
- Only values with at least 1 matching person are included
- Age groups sorted youngest to oldest (numeric extraction from "Onder X"), gender variants after base groups
- Member types sorted in priority order (new types from sync appear at end)
- Frontend caches with 5-minute staleTime

---

### Current User

**GET** `/rondo/v1/user/me`

Get information about the currently logged in user.

**Permission:** Logged in users only

**Response:**
```json
{
  "id": 1,
  "name": "Admin User",
  "email": "admin@example.com",
  "avatar_url": "https://...",
  "is_admin": true,
  "is_sponsor": false,
  "is_parent": true,
  "can_access_fairplay": false,
  "can_access_vog": false,
  "can_access_financieel": false,
  "can_access_match_compensation": false,
  "can_edit_financieel": false,
  "can_switch_accounts": false,
  "feedback_intro_seen": false,
  "profile_url": "https://.../wp-admin/profile.php",
  "admin_url": "https://.../wp-admin/",
  "linked_person_name": "Jan de Vries",
  "active_functies": ["Voorzitter", "Penningmeester"]
}
```

`linked_person_name` is `null` when the user has no linked person record. `active_functies` is an empty array when there are no current job titles. `is_parent` is derived from a current `child` relationship to a published, non-former person and controls whether a sponsor keeps **Mijn inschrijftaken** as their default landing page.

`can_access_match_compensation` controls the [match-compensation module](/features/match-compensation/#configuration-and-access) sidebar item and route. It includes eligible assigned registrators as well as administrators and finance users; it does not grant financial permissions.

`feedback_intro_seen` is `false` until the user acknowledges the one-time explanation beside the feedback button.

---

For Fairplay or financial viewers, `/user/me` also includes `current_discipline_season_id`. A present `null` means no current season is configured; older servers may omit the field, in which case the frontend falls back to `/current-season`.

### Parent-child Account Switcher

`can_switch_accounts` signals an eligible linked child under eighteen sharing a primary or secondary email address, or the return path to the original parent in a switched child session. Shared addresses alone do not allow switching to unrelated people or adult children. The flag does not expose names or prove mailbox ownership.

The cookie-authenticated `/rondo/v1/user/account-switcher` routes provide status (`GET`), email confirmation (`POST /verify` with `email`), switching (`POST /switch` with `person_id`) and selected-child account creation (`POST /activate` with `person_id`, returning the password setup URL). See [Account switching](/features/account-switching/#rest-api) for response fields, durable exact-address proof, revocation and errors.

---

### Acknowledge Feedback Introduction

**POST** `/rondo/v1/user/feedback-intro-seen`

Marks the one-time feedback explanation as acknowledged for the current account. The timestamp is stored in user meta, so the explanation stays dismissed across devices.

**Permission:** Logged in users only

**Success response (200):**
```json
{
  "feedback_intro_seen": true
}
```

---

### Change Password

**POST** `/rondo/v1/user/password`

Change the current user's password. On success all sessions are destroyed, requiring the user to log in again.

**Permission:** Logged in users only (demo user is blocked)

**Request body:**
```json
{
  "current_password": "old-password",
  "new_password": "new-secure-password"
}
```

**Success response (200):**
```json
{
  "success": true,
  "message": "Wachtwoord succesvol gewijzigd. Log opnieuw in."
}
```

**Error responses:**

| Status | Code | Message |
|--------|------|---------|
| 400 | `wrong_password` | Huidig wachtwoord is onjuist. |
| 403 | `demo_user` | Wachtwoord wijzigen is niet beschikbaar in de demo. |

---

### Request Password Reset Link

**POST** `/rondo/v1/user/password-reset`

Send the current user a one-time WordPress password-reset link. This is the profile fallback for
members who sign in through Magic Login and therefore do not know their generated account password.
Household placeholder addresses are routed to the account's `rondo_contact_email` address.

**Permission:** Logged in users only (demo user is blocked)

**Success response (200):**
```json
{
  "success": true,
  "message": "Controleer je e-mail voor een link om je wachtwoord in te stellen."
}
```

**Error responses:**

| Status | Code | Meaning |
|--------|------|---------|
| 403 | `demo_user` | Password changes are disabled for the demo account. |
| 422 | `no_contact_email` | The account has no deliverable contact address. |
| 500 | `password_reset_email_failed` | WordPress could not send the reset message. |

---

### Person Photo Upload

**POST** `/rondo/v1/people/{person_id}/photo`

Upload and set a person's profile photo. WordPress generates a random filename
and returns permission-checked image URLs. See [private member photos](/features/member-media/).

**Permission:** Must be able to edit the person

**Content-Type:** `multipart/form-data`

**Body:**
- `file` - Image file (JPEG, PNG, GIF, WebP)

**Response:**
```json
{
  "success": true,
  "attachment_id": 789,
  "filename": "member-0123456789abcdef0123456789abcdef.jpg",
  "thumbnail_url": "https://your-site.com/?rondo_member_media=789&size=thumbnail",
  "full_url": "https://your-site.com/?rondo_member_media=789&size=full"
}
```

---

### Remove a Sportlink profile photo

**DELETE** `/rondo/v1/people/{person_id}/photo` requires `manage_options` and
person-edit permission, with the current `knvb_id` in the request body.
Only a published exact-identity match can be processed. HTTP 200 returns
`{ "success": true, "outcome": "deleted" }`, or a protective outcome of
`absent`, `manual_photo_protected` or `unverified_photo`.
See [photo removal](/api/people/#remove-a-sportlink-profile-photo) for private-file
cleanup and retry behavior. This is a forward-import operation.

---

### Team Logo Upload

**POST** `/rondo/v1/teams/{team_id}/logo/upload`

Upload and set a team's logo. The filename is automatically generated from the team name.

**Permission:** Must be able to edit the team

**Content-Type:** `multipart/form-data`

**Body:**
- `file` - Image file (JPEG, PNG, GIF, WebP, SVG)

**Response:**
```json
{
  "success": true,
  "attachment_id": 789,
  "filename": "acme-corp-logo.png",
  "thumbnail_url": "https://...",
  "full_url": "https://..."
}
```

---

### Set Team Logo (by Media ID)

**POST** `/rondo/v1/teams/{team_id}/logo`

Set a team's logo from an existing media library item.

**Permission:** Must be able to edit the team

**Body:**
```json
{
  "media_id": 789
}
```

**Response:**
```json
{
  "success": true,
  "media_id": 789,
  "thumbnail_url": "https://...",
  "full_url": "https://..."
}
```

---

### Restore Relationship Type Defaults

**POST** `/rondo/v1/relationship-types/restore-defaults`

Restore default inverse relationship mappings and gender-dependent configurations.

**Permission:** Logged in users only

**Response:**
```json
{
  "success": true,
  "message": "Default relationship type configurations have been restored."
}
```

---

### Workspaces

**GET** `/rondo/v1/workspaces`

List all workspaces the current user is a member of.

**Permission:** Logged in users only

**Response:**
```json
[
  {
    "id": 1,
    "name": "My Workspace",
    "description": "Shared team workspace",
    "member_count": 3,
    "role": "owner"
  }
]
```

---

**GET** `/rondo/v1/workspaces/{id}`

Get single workspace with members.

**Permission:** Must be workspace member

**Response:**
```json
{
  "id": 1,
  "name": "My Workspace",
  "description": "Shared team workspace",
  "members": [
    {
      "user_id": 1,
      "display_name": "John Doe",
      "email": "john@example.com",
      "role": "owner"
    }
  ]
}
```

---

**POST** `/rondo/v1/workspaces`

Create a new workspace.

**Permission:** Logged in users only

**Body:**
```json
{
  "name": "New Workspace",
  "description": "Optional description"
}
```

---

**PUT** `/rondo/v1/workspaces/{id}`

Update workspace details.

**Permission:** Must be workspace owner or admin

**Body:**
```json
{
  "name": "Updated Name",
  "description": "Updated description"
}
```

---

**DELETE** `/rondo/v1/workspaces/{id}`

Delete a workspace.

**Permission:** Must be workspace owner

---

### Workspace Members

**POST** `/rondo/v1/workspaces/{id}/members`

Add a member to the workspace.

**Permission:** Must be workspace owner or admin

**Body:**
```json
{
  "user_id": 123,
  "role": "member"
}
```

---

**PUT** `/rondo/v1/workspaces/{id}/members/{user_id}`

Update member role.

**Permission:** Must be workspace owner or admin

**Body:**
```json
{
  "role": "admin"
}
```

---

**DELETE** `/rondo/v1/workspaces/{id}/members/{user_id}`

Remove a member from the workspace.

**Permission:** Must be workspace owner or admin

---

### Workspace Invites

**GET** `/rondo/v1/workspaces/{id}/invites`

List pending invites for a workspace.

**Permission:** Must be workspace owner or admin

---

**POST** `/rondo/v1/workspaces/{id}/invites`

Create and send an email invitation.

**Permission:** Must be workspace owner or admin

**Body:**
```json
{
  "email": "newuser@example.com",
  "role": "member"
}
```

---

**DELETE** `/rondo/v1/workspaces/{id}/invites/{invite_id}`

Revoke a pending invite.

**Permission:** Must be workspace owner or admin

---

**GET** `/rondo/v1/invites/{token}`

Validate an invite token (public endpoint).

**Permission:** Public (no authentication required)

**Response:**
```json
{
  "valid": true,
  "workspace_name": "Team Workspace",
  "invited_by": "John Doe",
  "role": "member"
}
```

---

**POST** `/rondo/v1/invites/{token}/accept`

Accept an invite and join the workspace.

**Permission:** Must be logged in

---

### Direct Sharing (People)

**GET** `/rondo/v1/people/{id}/shares`

Get list of users a person is shared with.

**Permission:** Must be post owner

**Response:**
```json
[
  {
    "user_id": 123,
    "display_name": "Jane Smith",
    "email": "jane@example.com",
    "avatar_url": "https://...",
    "permission": "view"
  }
]
```

---

**POST** `/rondo/v1/people/{id}/shares`

Share a person with another user.

**Permission:** Must be post owner

**Body:**
```json
{
  "user_id": 123,
  "permission": "view"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Shared successfully."
}
```

---

**DELETE** `/rondo/v1/people/{id}/shares/{user_id}`

Remove sharing from a user.

**Permission:** Must be post owner

**Response:**
```json
{
  "success": true,
  "message": "Share removed."
}
```

---

### Direct Sharing (Teams)

**GET** `/rondo/v1/teams/{id}/shares`

Get list of users a team is shared with.

**Permission:** Must be post owner

**Response:** Same format as People shares.

---

**POST** `/rondo/v1/teams/{id}/shares`

Share a team with another user.

**Permission:** Must be post owner

**Body:** Same format as People shares.

---

**DELETE** `/rondo/v1/teams/{id}/shares/{user_id}`

Remove sharing from a user.

**Permission:** Must be post owner

---

### User Search

**GET** `/rondo/v1/users/search`

Search accounts for staff workflows or room-reservation presenters. Results exclude the current user and are limited to ten accounts.

**Permission:** Logged-in staff (`AccessControl::is_staff()`), or users with access to the rooms feature who are eligible to book or hold a confirmed upcoming reservation. A holder can still find presenters after the role that originally allowed the booking ends.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | string | Yes | Search query (minimum 2 characters) |

**Response:**
```json
[
  {
    "id": 123,
    "display_name": "Jane Smith",
    "email": "jane@example.com",
    "avatar_url": "https://..."
  }
]
```

The example shows the Kader response. Only Kader can search login/email columns and receive `email`; other permitted users search display names and receive only `id`, `display_name` and `avatar_url`.

---

### Admin User List

**GET** `/rondo/v1/users`

Returns provisioned app users (users linked to a person record) for admin management screens.

**Permission:** Admin only

**Response:**
```json
[
  {
    "id": 12,
    "name": "Jane Doe",
    "email": "jane@example.com",
    "registered": "2026-02-20 09:15:00",
    "last_active": "2026-02-24 08:42:10",
    "linked_person_id": 345,
    "linked_person_name": "Jane Doe"
  }
]
```

`last_active` is `null` when no tracked activity exists yet.

---

### Daily login statistics

**GET** `/rondo/v1/users/login-statistics`

**Permission:** Admin only (`manage_options`). Returns an array of
`{ "date": "2026-12-24", "accounts": 2, "logins": 3 }` objects, newest first,
covering up to thirty site-local days since tracking began. Zero-login days are
included; no records returns `[]`. No user identities are returned. Counts record
completed password, Magic Login and Two Factor logins, excluding account switches.
See [daily login statistics](/features/multi-user/#daily-login-statistics).

---

### Mention Notifications Preference

**POST** `/rondo/v1/user/mention-notifications`

Update the user's preference for @mention notifications.

**Permission:** Logged in users only

**Body:**
```json
{
  "preference": "digest"
}
```

**Valid values:**
- `digest` - Include mentions in daily digest (default)
- `immediate` - Send email notification immediately when mentioned
- `never` - Do not notify me of mentions

**Response:**
```json
{
  "success": true,
  "mention_notifications": "digest"
}
```

The preference is also returned by GET `/rondo/v1/user/notification-channels` as part of the response:
```json
{
  "channels": ["email"],
  "notification_time": "09:00",
  "mention_notifications": "digest"
}
```

---

### Workspace Member Search

**GET** `/rondo/v1/workspaces/members/search`

Search for workspace members for @mention autocomplete.

**Permission:** Logged in users only

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace_ids` | string | Yes | Comma-separated workspace IDs |
| `query` | string | Yes | Search query for member names |

**Response:**
```json
[
  {
    "id": 123,
    "name": "Jane Smith",
    "email": "jane@example.com"
  }
]
```

---

### Invoice Endpoints

Invoice reads require the `financieel_read` capability; writes require `financieel`, which implies it.

---

**GET** `/rondo/v1/invoices/statistics`

Returns rolling 7- and 30-day payment totals, average payment lead time, installment-plan counts, 30 daily income buckets, 12 monthly income buckets, and two current-season invoice distributions. `invoice_payment_status` counts fully paid, installment, and open invoices for the selected invoice type. `invoice_amount_status` returns the collected, outstanding, and total principal for that same selection. Installment administration fees are excluded from this principal split. Both distributions exclude drafts, cancelled invoices, and credits. Pass `invoice_type=membership|discipline|manual` to filter all statistics by invoice type. Membership invoices use their explicit sports season; other invoice types use the sports season containing their sent date. The legacy membership-only fields remain available for existing clients. Credit invoices are excluded because they are not income.

---

**GET** `/rondo/v1/invoices`

List invoices with optional filters. Fully paid invoices include `paid_at` as an RFC 3339 timestamp. For installment plans this is the latest payment timestamp once every installment is paid.

**Parameters:**

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `status` | string | (all) | Filter by status: `draft`, `sent`, `paid`, `overdue` |
| `person_id` | int | 0 | Filter by person |
| `type` | string | (all) | Filter by type: `membership`, `discipline` |
| `payment_plan` | string | (all) | Filter by plan: `full`, `quarterly_3`, `monthly_8` |
| `view` | string | Full list | `table`, `contribution` or `dashboard` compact read model |
| `table_status` | string | (all) | For `view=table`: stored status or `unpaid` (excludes paid/cancelled) |

---

Compact invoice views require the same `financieel_read` permission as the full list:

- `view=table` returns table rows for the selected stored status, omitting customer email/address and payment details. Other table filters, sorting and CSV export use those returned rows. The UI defaults to `table_status=unpaid`; switching status clears selections.
- `view=contribution` returns linked membership/discipline amounts as `person: { id, name }`, `invoice_type` and `total_amount`, across the otherwise selected invoices. It does not implicitly restrict the season.
- `view=dashboard` returns only `byStatus` counts for draft/sent/overdue and `amountByStatus` for sent/overdue.

**GET** `/rondo/v1/invoices/open-count` returns `{ "count": 0 }` for stored sent/overdue invoices after the normal overdue check. It requires `financieel_read` and formats no invoice details.

**GET** `/rondo/v1/invoices/{id}`

Get a single invoice with full details including line items, installment data, person summary, and the canonical `paid_at` timestamp. Each paid installment also exposes its own `paid_at` timestamp.

---

**POST** `/rondo/v1/invoices`

Create a new invoice (typically used for discipline case invoices).

---

**DELETE** `/rondo/v1/invoices/{id}`

Delete an invoice.

---

**POST** `/rondo/v1/invoices/{id}/status`

Update invoice status.

**Body:**
```json
{
  "status": "paid"
}
```

---

**POST** `/rondo/v1/invoices/{id}/generate-pdf`

Generate or regenerate PDF for an invoice.

---

#### Invoice file downloads

- `GET /rondo/v1/invoices/{id}/pdf` streams the invoice PDF.
- `GET /rondo/v1/invoices/{id}/qr` streams the payment QR image as PNG.

Both routes require finance read access. Missing records or files return HTTP 404.
The read-only `pdf_path` and `qr_code_path` fields hold storage references.
See [private invoice storage](/features/invoicing/#private-invoice-storage).

---

**POST** `/rondo/v1/invoices/{id}/send`

Send invoice email to the linked person. Updates status to `sent` and records `sent_date`.

Optional body field:
- `recipient` — send a test mail to this address instead of the normal recipients. BCC is skipped and draft invoices remain in `draft`.

---

**POST** `/rondo/v1/invoices/{id}/resend`

Resend a previously sent invoice email.

Optional body field:
- `recipient` — send the resend as a test mail to this address only.

---

**POST** `/rondo/v1/invoices/{id}/regenerate-payment-link`

Check outstanding Mollie links before regeneration; a newly discovered payment returns HTTP 409 `payment_received`. Membership invoices retain their `/betaling/{token}` URL while installment selection remains enabled. A partially paid plan cannot be replaced with a full-amount direct link (`installment_paid`, 409). A completed plan manually reopened as unpaid can receive a new full-amount link. Old direct links are archived and their historical lookups retained.

---

**POST** `/rondo/v1/invoices/{id}/close-payment-reviews`

Sign off all outstanding received-payment reviews. Requires financial write permission (`financieel`); no body is required. Returns the updated invoice detail, with handled entries removed from `payment_reviews`. The stored audit includes handling time and user. This does not refund money or settle an unmatched amount. See [payment reviews](/features/payments/#payments-requiring-review).

---

**GET** `/rondo/v1/invoices/{id}/qr`

Download the QR code image for the invoice payment link.

---

**POST** `/rondo/v1/invoices/{id}/reset-payment-state`

Reset payment state for an invoice (test/debug mode only).

---

**POST** `/rondo/v1/invoices/{id}/toggle-installments`

Enable or disable installments for a specific invoice.

Disabling checks outstanding payments and retires the old plan's links first. Paid installments or a newly discovered payment return HTTP 409 `installment_paid`; failure to close a link returns HTTP 502 `mollie_archive_failed`.

**Body:**
```json
{
  "disabled": true
}
```

---

**GET** `/rondo/v1/invoices/invoiced-cases`

Get discipline case IDs that already have invoices for a given person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `person_id` | int | Yes | Person to check |

---

### Bulk Invoice Creation

**POST** `/rondo/v1/fees/bulk-create-invoices`

Start a bulk invoice creation job for all uninvoiced members.

**Permission:** Admin only

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `season` | string | No | Season key (e.g., `2025-2026`); defaults to the current season |
| `confirmed` | boolean | Yes | Must be `true`; unconfirmed bulk invoice requests return HTTP 400 |

---

**GET** `/rondo/v1/fees/bulk-invoice-job`

Get progress of the current bulk invoice job.

**Permission:** Admin only

**Response:**
```json
{
  "status": "running",
  "total": 150,
  "processed": 45,
  "created": 42,
  "skipped": 3,
  "errors": []
}
```

---

**POST** `/rondo/v1/fees/create-membership-invoice`

Create a membership invoice for a single person.

**Permission:** Admin only

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `person_id` | int | Yes | Person to invoice |
| `season` | string | No | Season key (defaults to current) |

---

### Mollie Webhook

**POST** `/rondo/v1/mollie/webhook`

Public webhook endpoint called by Mollie when payment status changes. No authentication required — validates via Mollie API callback.

**Permission:** Public (`__return_true`)

Accepts a payment-link `id` (`pl_xxx`); legacy transaction IDs are ignored. Status, currency and amount are re-read from Mollie. HTTP 200 acknowledges handled, unpaid or unknown links; a known payment that cannot be checked or applied returns HTTP 503 with `ok: false` for retry. Amount mismatches are acknowledged and recorded for financial review. See [payment confirmation](/features/payments/#payment-confirmation-flow).

---

## Response Enhancements

### Fee List Invoice Enrichment

The default `GET /rondo/v1/fees` response enriches each member's fee data with invoice information when invoices exist. Compact views described in [Membership fees](/features/membership-fees/#compact-finance-reads) have separate contracts:

```json
{
  "id": 123,
  "first_name": "Jan",
  "final_fee": 172.50,
  "invoice_id": 456,
  "invoice_number": "C2026-001",
  "invoice_status": "sent",
  "invoice_total": 172.50,
  "invoice_outstanding": 115.00,
  "installment_plan": "quarterly_3",
  "installment_count": 3,
  "paid_installments": 1
}
```

The invoice fields are `null` when no invoice exists for the member. `invoice_outstanding` contains the unpaid contribution principal, excluding installment administration fees. Draft and cancelled invoices return `null` because no active amount is due. Paid invoices return `0`.

### Fee Settings Installment Fields

The `GET /rondo/v1/membership-fees/settings` response includes installment plan flags for each season:

```json
{
  "current_season": {
    "key": "2025-2026",
    "categories": { ... },
    "family_discount": { ... },
    "installment_plan_3_enabled": true,
    "installment_plan_8_enabled": true
  }
}
```

These can be updated via `POST /rondo/v1/membership-fees/settings` by including `installment_plan_3_enabled` and/or `installment_plan_8_enabled` boolean parameters.

### Add a parent/guardian

**POST** `/rondo/v1/people/{person_id}/parents`

Requires `ledenadministratie` or administrator access. The child must be an active person with a KNVB ID and fewer than two parent relationships.

Link an existing person:

```json
{ "mode": "existing", "parent_id": 456 }
```

Create and link a new parent/guardian:

```json
{
  "mode": "new",
  "name": "Noor van Dijk",
  "email": "noor@example.org",
  "phone": "06 12345678"
}
```

The response includes `child_id`, `parent_id`, `created`, and `status: "pending"`.

### Update parent synchronization status

**POST** `/rondo/v1/people/{person_id}/parent-sync-status`

Administrator-only integration callback used by `rondo-sync` after a verified Sportlink write. Payload fields are `parent_id`, `state` (`pending`, `synced`, or `error`), optional `slot` (`1` or `2`), and optional `message`. Person responses expose the resulting list as top-level `parent_sync_statuses`.

### Import Sportlink parent slot observations

**POST** `/rondo/v1/people/parent-slot-observations`

Administrator-only import endpoint. Send `observations` (1–100 entries), each with `person_id`, the child's `knvb_id`, `observed_at` (RFC 3339 source snapshot date), and `slots`: exactly two objects containing `slot` (1 or 2), `email`, and `name`. Empty source values must be explicit empty strings. Partial source responses must not be submitted.

The endpoint verifies the child's identity and matches source slots only against existing published parent relationships using email and name. It stores only the resolved parent IDs, slot numbers and observation date in native post metadata. It does not change contacts, relationships, modification dates, or reverse-sync callbacks. Older observations cannot replace newer ones. `parent_sync_statuses` includes imported results with `source: "sportlink_import"`; pending/error callbacks and newer write confirmations take priority.

The response contains a `results` entry for each child, with `observed` and `matched`, a skip `reason` (`stale` or `inactive`), or a per-child `error`. Invalid payloads receive HTTP 400; callers must check per-child results even on HTTP 200.

### Person Relationships Expansion

The `rest_prepare_person` filter automatically expands relationship data in person responses:

```json
{
  "acf": {
    "relationships": [
      {
        "related_person": 123,
        "person_name": "Jane Doe",
        "person_thumbnail": "https://...",
        "relationship_type": 5,
        "relationship_name": "Spouse",
        "relationship_slug": "spouse",
        "relationship_label": ""
      }
    ]
  }
}
```

### ACF Fields on Relationship Types

Relationship type taxonomy terms include ACF fields in their REST response:

```json
{
  "id": 5,
  "name": "Parent",
  "slug": "parent",
  "acf": {
    "inverse_relationship_type": 6,
    "is_gender_dependent": false,
    "gender_dependent_group": ""
  }
}
```

---

## Error Responses

All endpoints return standard WordPress REST error format:

```json
{
  "code": "rest_forbidden",
  "message": "You do not have permission to access this item.",
  "data": {
    "status": 403
  }
}
```

Common error codes:

| Code | Status | Description |
|------|--------|-------------|
| `rest_forbidden` | 403 | Access denied |
| `rest_not_found` | 404 | Resource not found |
| `rest_invalid_param` | 400 | Invalid parameter |
| `not_logged_in` | 401 | Authentication required |

---

### Functie-Capability Map (Admin Only)

Manage the mapping between Sportlink "functies" (club-level roles) and Rondo permission roles.

**GET** `/rondo/v1/functie-capability-map`

Returns the current functie-to-role mapping.

**Permission:** Admin only

**Response:**
```json
{
  "map": {
    "Voorzitter": { "rondo_bestuur": true },
    "Penningmeester": { "rondo_financieel": true },
    "Wedstrijdsecretaris mDWF": { "rondo_wedstrijdzaken": true }
  }
}
```

---

**POST** `/rondo/v1/functie-capability-map`

Update the functie-to-role mapping.

**Permission:** Admin only

**Body:**
```json
{
  "map": {
    "Voorzitter": { "rondo_bestuur": true },
    "Penningmeester": { "rondo_financieel": true }
  }
}
```

**Response:**
```json
{
  "success": true,
  "map": { ... }
}
```

---

### Commissie-Capability Map (Admin Only)

Manage the mapping between current commissie memberships and Rondo permission roles.

**GET** `/rondo/v1/commissie-capability-map`

Returns `{ map, commissies, roles }`. Map keys are commissie post IDs and values are objects of
role slugs to booleans.

**POST** `/rondo/v1/commissie-capability-map`

Replaces the mapping. The body uses this shape:

```json
{
  "map": {
    "2668": { "rondo_fairplay": true },
    "2669": { "rondo_financieel": true }
  }
}
```

Scheduled and on-demand capability syncs combine this mapping with the functie mapping. Ended
commissie memberships no longer grant their mapped roles.

---

### User Provisioning (Admin Only)

Create WordPress user accounts from person records and manage provisioning settings.

**POST** `/rondo/v1/people/{person_id}/provision`

Provision a WordPress user account for a person. Creates a user with the Rondo User role, links it bidirectionally to the person record, and optionally sends a welcome email.

**Permission:** Admin only

**Response:**
```json
{
  "success": true,
  "user_id": 42,
  "person_id": 789,
  "welcome_email_sent": true
}
```

---

**GET** `/rondo/v1/provisioning/settings`

Returns current provisioning settings including the welcome email template.

**Permission:** Admin only

**Response:**
```json
{
  "welcome_email_subject": "Welkom bij Rondo",
  "welcome_email_body": "Beste {{naam}},\n\nJe account is aangemaakt...",
  "auto_send_welcome_email": true
}
```

---

**POST** `/rondo/v1/provisioning/settings`

Update provisioning settings.

**Permission:** Admin only

**Body:**
```json
{
  "welcome_email_subject": "Welkom bij Rondo",
  "welcome_email_body": "Beste {{naam}},\n\nJe account is aangemaakt...",
  "auto_send_welcome_email": true
}
```

---

### Volunteer Role Classification (Admin Only)

Manage how Sportlink job titles are classified for volunteer status calculation.

**GET** `/rondo/v1/volunteer-roles/available`

Returns all distinct `job_title` values from `work_history` across all person posts.

**Permission:** Admin only

**Response:** Array of strings (role names), sorted alphabetically.

---

**GET** `/rondo/v1/volunteer-roles/settings`

Returns current and default role classification arrays.

**Permission:** All authenticated users (read access for team detail page player/staff split)

**Response:**
```json
{
  "player_roles": ["Aanvaller", "Keeper", ...],
  "excluded_roles": ["Donateur", "Erelid", ...],
  "default_player_roles": ["Aanvaller", "Keeper", ...],
  "default_excluded_roles": ["Donateur", "Erelid", ...]
}
```

---

**POST** `/rondo/v1/volunteer-roles/settings`

Update role classifications. Triggers volunteer status recalculation for all people.

**Permission:** Admin only

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `player_roles` | array | Role names classified as player (not volunteer) |
| `excluded_roles` | array | Role names excluded from volunteer count entirely |

**Response:**
```json
{
  "player_roles": ["Aanvaller", ...],
  "excluded_roles": ["Donateur", ...],
  "people_recalculated": 245
}
```

**WordPress Options:**
- `rondo_player_roles` - Array of player role names
- `rondo_excluded_roles` - Array of excluded role names

When no option is set, hardcoded defaults from `VolunteerStatus` class are used.

---

## Related Documentation

- [Access Control](../features/access-control.md) - How permissions work
- [User Provisioning](../features/user-provisioning.md) - Provisioning user accounts
- [Data Model](../data-model.md) - Post types and fields
- [VOG Filtered People](./vog-filtered-people.md) - VOG tab endpoint with KNVB IDs and volunteer filters


---

### Membership Passes

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/rondo/v1/membership-passes/people/{person_id}/qr-token` | Issue signed membership pass QR token |
| POST | `/rondo/v1/membership-passes/verify` | Validate scanned membership pass token |

Detailed reference: `api/membership-passes.md`.


### Newsletter Preparation and Testmail

Newsletter routes require approved communication access and an item with the configured active newsletter channel. Settings and signing-profile writes additionally require administrator access.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET / PUT | `/rondo/v1/communications/{id}/newsletter` | Read or partially save a draft with its revision |
| POST | `/rondo/v1/communications/{id}/newsletter/preview` | Render a temporary draft without saving |
| POST | `/rondo/v1/communications/{id}/newsletter/review` | Check saved content and audiences; issue a ten-minute review token |
| POST | `/rondo/v1/communications/{id}/newsletter/export` | Create or update a verified Laposta draft using `token` and optional boolean `force` |
| POST | `/rondo/v1/communications/{id}/newsletter/testmail` | Request one testmail with `email` and the current `revision` |

Testmail requires an unchanged, verified export and an unchanged, editable remote campaign. HTTP 200 returns `{ "email": "tester@example.org", "status": "requested" }`; this confirms the request, not delivery. Invalid input returns 400, stale or conflicting state 409, and uncertain testmail results 502 without automatic retry. Campaign scheduling and audience delivery remain in Laposta.

An export conflict on a known editable draft returns HTTP 409 `newsletter_remote_conflict` with `data.can_force: true`. After explicit confirmation, retry with the current review `token` and `force: true` to replace remote content and settings. Non-null, non-boolean force values return HTTP 400 `newsletter_force_invalid`. Review ownership, fingerprint, audience, locking and remote delivery-state checks still apply; uncertain creation without a resolved campaign ID cannot be forced. This operation does not send the campaign.

Export verifies a separate readback against the non-empty HTML acknowledged by Laposta for the same campaign ID, allowing provider HTML normalization. Missing or mismatched import acknowledgement returns HTTP 502 `newsletter_import_uncertain`; changed content or settings on readback returns HTTP 409 `newsletter_verify_failed`. Neither marks the export verified, including when `force` is true.

Newsletter draft responses include `import_warning`, an empty string when no warning is stored. A Laposta content-import warning returns HTTP 409 with code `newsletter_import_warning`; its translated message persists across GET requests and editor reloads, with status `attention` and testmail blocked. Image and stylesheet warnings include sanitized HTTP(S) file addresses, preserving encoded filenames while omitting URL credentials, queries, fragments and arbitrary remote error text. A subsequent content import without warnings clears the message; export still requires successful remote verification.

See [Nieuwsbrieven met Laposta](../../features/newsletters/) for configuration, rendering, recovery and the complete route list.

## Club configuration: feedback notice

Approved authenticated users can read `GET /rondo/v1/config`; only administrators can write `POST /rondo/v1/config`. The `feedback_notice` object contains `enabled` (boolean), `title`, `text` and `email` (strings). Partial writes preserve omitted properties; additional properties are rejected by the route schema. Enabled notices require a title, text and valid contact email; invalid settings return HTTP 400 without replacing the saved notice. See [Feedback Agent](/features/feedback-agent/#configurable-feedback-notice) for rendering, defaults and storage.

## Guest passes

`GET /rondo/v1/guest-passes/me` returns the linked account's team guest slots and
eligible Businessclub slots. The create and replace routes accept `sponsor_id`
to select a company. See [Guest-pass storage and API](/features/membership-passes/#guest-pass-storage-and-api)
for slot limits and validation.

## Volunteer planning and mailing

The private `/rondo/v1/volunteer-plans` routes generate, review, edit, publish and
close proposals. They require `manage_options` or `vrijwilligers`, enforce record
visibility and return `Cache-Control: private, no-store`. Writes to an existing
proposal require its current integer `revision`. Publish individual assignments
with `row_indices` or use `shift_ids` for whole shifts. See
[Volunteer planning proposals](/features/volunteer-planning/#rest-contract) for
the full route list, continuation and approval rules.

`GET /rondo/v1/volunteer-exclusions` lists visible, published people currently
excluded from automatic planning. `PUT /rondo/v1/volunteer-exclusions/{person_id}`
requires `enabled` and a nonblank `reason` of at most 1,000 characters when
enabling. It preserves the original timestamp on repeated enables and clears
the reason and timestamp when disabling. A missing or inaccessible person
returns HTTP 404. Both routes require `manage_options` or `vrijwilligers` and
return `Cache-Control: private, no-store` on success.

Each row contains `id`, `name` and the canonical `fields` object with
`planner_excluded`, `planner_exclusion_reason` and `planner_excluded_since`.
The timestamp includes the site's timezone offset. The three fields are
permission-filtered and read-only through general person endpoints. See
[Per-person exclusions](/features/volunteer-planning/#per-person-exclusions).

`GET /rondo/v1/volunteer-mailing` exposes aggregate delivery status and configured
notification addresses to the same permission group. `PUT` requires
`overview_email` and optionally accepts `planner_email`; empty strings disable
the respective messages. See
[Weekly volunteer recruitment email](/features/email-delivery/#weekly-volunteer-recruitment-email)
for selection, validation and duplicate-send safeguards.

## Surveys

`/rondo/v1/surveys` provides survey management, invitation preparation and delivery,
results and CSV export. Independent `enquetes` and `enquete_resultaten` rights
separate editing from answer access. Public participants use
`/rondo/v1/public-surveys/{id}` with a signed challenge and, for personal links,
an invitation token. See [surveys](/features/surveys/#rest-contract) for all routes,
version rules, validation limits and privacy modes.

See the [survey analysis REST contract](/features/survey-analysis/#rest-contract)
for shared result filters, analysis profiles, open-answer labels, immutable
conclusions, internal follow-up and round comparisons.

## Volunteer policy statistics

`GET /rondo/v1/volunteer-statistics` accepts an optional `season`. Its
`policy` and `policy_history` fields expose current progress and stored daily
observations. See [volunteer policy calculations](/features/volunteer-policy/).
