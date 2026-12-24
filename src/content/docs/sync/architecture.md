---
title: "Sync Architecture"
---

Sportlink Club is the member administration system used by Dutch sports clubs, mandated by the KNVB (Royal Dutch Football Association). It is the single source of truth for member data, with an internal Navajo API used by its web interface. This tool extracts member data from Sportlink and syncs it to the systems where it's actually needed: Laposta for email marketing, Rondo Club (a WordPress site) for club management, and FreeScout for helpdesk support. It also pulls contribution data from Nikki, a separate financial system. The goal is to keep all downstream systems in sync with Sportlink automatically, so club volunteers never have to enter the same data twice.

## System Overview

```mermaid
graph LR
    SL[Sportlink Club]
    NK[Nikki]
    SYNC[Rondo Sync Tool<br>+ SQLite databases]
    ST[Rondo Club]
    LP[Laposta]
    FS[FreeScout]

    SL -->|Members, teams,<br>functions, discipline| SYNC
    NK -->|Contributions| SYNC
    SYNC -->|Members, custom fields| LP
    SYNC -->|Members, parents, teams,<br>commissies, work history,<br>photos| ST
    SYNC -->|Customers| FS
    FS -->|Conversations| SYNC
    ST -->|Field changes| SYNC
    SYNC -->|Reverse sync| SL
```

### Source transports

The [internal Sportlink API reference](/sync/sportlink-api/) documents the known
Navajo endpoints, authentication, parameters, consumed response fields and
browser-write boundaries, with a pinned source revision and explicit coverage
gaps.

Sportlink reads default to the direct Navajo HTTP client; Sponsit reads use a direct Laravel/Inertia client. See [HTTP clients](/sync/direct-http-clients/) for authentication, private caches, configuration and the fallback rules per step. Callers supplying a shared browser page retain the Playwright path. Nikki still uses browser scraping of HTML tables and CSV exports. Reverse sync still fills in Sportlink's web forms through Playwright.

On the browser path, `loginToSportlink()` waits up to 45 seconds after OTP submission for the identity-provider redirect to return to `clubweb.sportlink.com` before checking the authenticated page. Shared source readers observe the SPA's retry after an initial 401. Targeted onboarding reads add one bounded recovery attempt through the shared session; see [Sportlink source-read recovery](/features/onboarding/#sportlink-source-read-recovery) for validation and retry limits.

## Schedules

Automatic schedules are editable through **Beheer → Sync schedules** and persisted in `data/sync-schedules.json`. One minute dispatcher starts due allowlisted pipelines; dashboard predictions, overdue checks and watchdog budgets use the same saved configuration. Manual runs remain available when automation is disabled.

See [Editable Sync Schedules](/sync/schedules/) for the ten default cadences, cron migration, locking and DST rules. Twelve keeps its separate hourly check and club opening windows. Missed dispatcher slots are not caught up after downtime.

## API Load Management

Every pipeline is designed to keep data as fresh as possible while minimizing API calls and avoiding overload on external services.

### Selective Sync via Hash-Based Change Detection

All pipelines use **hash-based change detection**. Each record gets a SHA-256 hash of its data (`source_hash`). On sync, the hash is compared to `last_synced_hash`. API calls only happen when hashes differ. This means:

- Local work (reading SQLite, computing hashes) runs every time -- this is cheap
- Expensive work (API calls to Laposta/Rondo Club/FreeScout) only runs for actual changes
- On a typical run with no changes, zero API calls are made

The Functions pipeline prioritizes members updated in Sportlink within the last 2 days and VOG-filtered volunteers. Because Sportlink does not reliably change a member's `LastUpdate` when only a function or committee assignment changes, each scheduled run also checks a deterministic quarter of all active members. The four daily runs therefore cover everybody once per day without scraping all ~1000+ members four times daily.

### Rate Limiting and Delays

Request pacing depends on the target and transport:

| Target | Delay | Notes |
|--------|-------|-------|
| Laposta API | At least 2.5s between request starts | Shared per-process queue in `lib/laposta-client.js`; bounded HTTP 429 retries |
| Rondo Club API | Exponential backoff on errors | 1s, 2s, 4s on retries |
| Rondo Club photo uploads | 2s between uploads | Both upload and delete operations |
| Nikki to Rondo Club | 500ms between updates | |
| Photo downloads (Sportlink) | Sequential direct reads | Browser path retains random jitter |
| Sportlink Functions direct reads | Up to eight members concurrently | Bounded worker pool |
| FreeScout API | Exponential backoff on errors | 1s, 2s, 4s on 5xx errors |
| Sportlink browser scraping | 500ms-1.5s between members | Random jitter to avoid patterns |
| Reverse sync (Sportlink) | 1-2s between members | Random jitter, exponential backoff on errors |

See [Laposta rate-limit recovery](/sync/pipeline-people/#laposta-rate-limit-recovery)
for provider cooldowns, the per-attempt deadline and errors that are never replayed.

---

## Pipelines

Each pipeline has its own detailed documentation page covering step-by-step flow, field mappings, CLI flags, error handling, and source files.

| Pipeline | What it does | Details |
|----------|-------------|---------|
| [People](/sync/pipeline-people/) | Downloads members from Sportlink, syncs to Laposta + Rondo Club, handles photos | 7-step flow: download, prepare Laposta, submit Laposta, submit Rondo Club (members + parents + birthdate), download photos, upload photos, reverse sync |
| [Nikki](/sync/pipeline-nikki/) | Downloads contribution data from Nikki, writes per-year financial fields to Rondo Club | Playwright scraping of HTML tables + CSV; aggregates multiple contribution lines per member per year |
| [Twelve](/sync/pipeline-twelve/) | Imports browser exports and source VAT tables into existing Rondo daily reports | Private snapshots, financial reconciliation, provisional days, sequential idempotent imports |
| [Teams](/sync/pipeline-teams/) | Downloads team rosters from Sportlink, creates team posts, links members via work history | 3-step flow: download teams, sync teams to Rondo Club, sync work history to person posts |
| [Functions](/sync/pipeline-functions/) | Scrapes committee memberships and free fields from Sportlink | Runs in daily (recent) and weekly (full) modes; also scrapes FreeScout ID, VOG date, and financial block used by the People pipeline |
| [FreeScout](/sync/pipeline-freescout/) | Syncs minimal customer identities to FreeScout; downloads conversations as activities | Stores only customer names and email addresses in profiles. Live member context comes from the Rondo Integration sidebar. Downloads FreeScout conversations and creates activities in Rondo Club. |
| [Discipline](/sync/pipeline-discipline/) | Downloads discipline cases from Sportlink, syncs to Rondo Club | Cases linked to person posts via `knvb_id`; categorized by season taxonomy |
| [Reverse Sync](/sync/reverse-sync/) | Detects field changes in Rondo Club, pushes back to Sportlink | Two-phase: change detection + browser automation sync with conflict resolution. Syncs contact fields, addresses, and administrative fields. |

---

## Databases

Four SQLite databases on the server at `/srv/rondo-sync/data/` track sync state. See [Database Schema](/sync/database-schema/) for full table definitions.

| Database | Purpose | Key Tables |
|---|---|---|
| `laposta-sync.sqlite` | Laposta sync + Sportlink run data | `members`, `laposta_fields`, `sportlink_runs` |
| `rondo-sync.sqlite` | Rondo Club ID mappings + all Sportlink scraped data | `rondo_club_members`, `rondo_club_parents`, `rondo_club_teams`, `rondo_club_commissies`, `rondo_club_work_history`, `rondo_club_commissie_work_history`, `sportlink_member_functions`, `sportlink_member_committees`, `sportlink_member_free_fields`, `sportlink_team_members` |
| `nikki-sync.sqlite` | Nikki contribution data | `nikki_contributions` |
| `freescout-sync.sqlite` | FreeScout customer mappings + conversation tracking | `freescout_customers`, `freescout_conversations` |

The `rondo_club_id` mapping (knvb_id -> WordPress post ID) is critical: without it, syncs create duplicate entries instead of updating existing ones. All databases live on the production server only.

---

## Locking

Each sync type uses `flock` via `scripts/sync.sh` to prevent overlapping runs of the same type. Different sync types can run in parallel. Lock files: `.sync-{type}.lock` in the project directory.
