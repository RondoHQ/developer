---
title: "Teams Pipeline"
---


Downloads team rosters from Sportlink, creates team posts in Rondo Club, and links members to teams via dated work history.

## Schedule

Runs **weekly** on Sunday at 6:00 AM (Amsterdam time).

```bash
scripts/sync.sh teams           # Production (with locking + email report)
node pipelines/sync-teams.js --verbose    # Direct execution (verbose)
```

## Pipeline Flow

```
pipelines/sync-teams.js
├── Step 1: steps/download-teams-from-sportlink.js   → data/rondo-sync.sqlite
├── Step 2: steps/submit-rondo-club-teams.js          → Rondo Club API (teams)
├── Step 3: steps/submit-rondo-club-work-history.js   → Rondo Club API (quick work_history)
└── Step 4: steps/submit-rondo-club-player-history.js → Sportlink details + Rondo Club API (dated work_history)
```

## Step-by-Step Details

### Step 1: Download Teams from Sportlink

**Script:** `steps/download-teams-from-sportlink.js`
**Function:** `runTeamDownload({ logger, verbose, page, session, rosters })`

1. Uses `SportlinkApi` for direct authenticated reads by default
2. Falls back to the browser path on direct failure in automatic mode
3. Fetches the team lists and player/staff JSON endpoints:
   - `UnionTeams` (KNVB-assigned teams, preferred source)
   - `ClubTeams` (club-assigned teams, fallback)
4. For each team, fetches the team roster:
   - Players with their roles (Speler, Keeper, etc.)
   - Staff members with their roles (Trainer, Leider, etc.)
5. Stores team metadata in `data/rondo-sync.sqlite` → `rondo_club_teams`:
   - `team_name`, `sportlink_id`, `game_activity`, `gender`, `player_count`, `staff_count`
6. Stores team membership in `data/rondo-sync.sqlite` → `sportlink_team_members`:
   - `sportlink_team_id`, `sportlink_person_id`, `role_description`

**Output:** `{ success, teamCount, memberCount, currentSportlinkIds }`

`currentSportlinkIds` comes directly from validated UnionTeams and ClubTeams responses. Both pipelines pass this snapshot to the team sync; the accumulated tracking database must never be used as the current source list.

#### Authentication recovery and complete snapshots

On the browser path, `readTeamPage()` matches exact endpoint suffixes and GET requests for both team lists and player/staff rosters. It waits up to 60 seconds per response, allowing Sportlink's own token refresh to recover an initial HTTP 401. If the wait expires after a 401, or the page visibly reports **Je bent uitgelogd omdat je een tijdje niet actief was.**, it calls `session.relogin()` once for that page and reads all its responses again. A plain timeout without that evidence, HTTP 403 or HTTP 500 fails without reauthentication. Persistent authentication failure also fails the download.

Direct downloads validate all rosters before replacing the source cache. Teams are processed sequentially, with player and staff requests paired. See [HTTP clients](/sync/direct-http-clients/).

Standalone browser downloads own and close their `SportlinkSession`. Callers sharing a `page` must also pass its `session` for recovery and retain responsibility for closing it. Both team lists require a `Team` array; every roster response requires a `Person` array, which may be empty. Failed or malformed responses abort before `clearTeamMembers()` and preserve the entire previous team-member snapshot. Failure returns `success: false` with `error` and no `currentSportlinkIds`, preventing missing-team cleanup from using an incomplete download. With `rosters: false`, only validated team lists are returned and no source cache is written.

**Rate limiting:** Direct team reads are sequential with paired roster requests; the browser path retains 500ms-1.5s random jitter between member scrapes.

### Step 2: Sync Teams to Rondo Club

**Script:** `steps/submit-rondo-club-teams.js`
**Function:** `runSync({ logger, verbose, force, currentSportlinkIds })`

1. Reads all teams from `data/rondo-sync.sqlite` → `rondo_club_teams`
2. For each team where `source_hash != last_synced_hash`:
   - **No `rondo_club_id`**: `POST /wp/v2/teams` (create new team)
   - **Has `rondo_club_id`**: `PUT /wp/v2/teams/{rondo_club_id}` (update existing)
3. Stores returned WordPress post ID as `rondo_club_id`
4. Updates `last_synced_hash` on success
5. Detects tracked teams missing from the fresh, complete, non-empty Sportlink snapshot. Missing teams are excluded from create/update, including force runs.
6. Verifies each missing team's WordPress ID, post type, title and `publicteamid`. Untracked teams are never automatically removed.
7. Reads all accessible non-deleted persons, including former members and unpublished records. Trashed persons remain outside REST access; their original team references stay recoverable because archived team posts are retained. A missing team with an unended role is deferred and reported for source-history reconciliation; disappearance alone never invents an end date.
8. Converts historical references to `team_id: null`, `team_name_text` and `entity_type: external_team`, retaining roles, dates and other row values. Each save is independently read back, followed by a complete scan of accessible references. Verification also accounts for the existing former-member lifecycle: saving history can close other still-current roles at the membership end date (or today when that date is unavailable). Any other difference stops archival.
9. Moves only verified, unreferenced teams to **draft**, verifies their status and then removes their local sync mapping. The team post is retained; normal published-team lists no longer include it.

**Output:** `{ total, synced, created, updated, skipped, archived, errors }`

**Team renames:** Uses `sportlink_id` as the conflict key, so renamed teams update the existing WordPress post instead of creating duplicates.

### Preview or apply missing-team cleanup

Run on the production sync host as the service account, under the teams lock:

```bash
cd /srv/rondo-sync
sudo -u rondo-sync -H flock -n /srv/rondo-sync/.sync-teams.lock node tools/retire-missing-teams.js
sudo -u rondo-sync -H flock -n /srv/rondo-sync/.sync-teams.lock node tools/retire-missing-teams.js --apply
```

Both commands fetch only the fresh Sportlink team lists, without downloading rosters or changing the local source cache. Preview reports candidates and historical reference counts without writing to WordPress; `--apply` preserves history and archives the verified teams. Failed, malformed and empty snapshots cannot trigger cleanup. Individual roster failures do not make an existing team disappear from the source list.

### Step 3: Sync Work History

**Script:** `steps/submit-rondo-club-work-history.js`
**Function:** `runSync({ logger, verbose, force })`

1. Reads team membership from `sportlink_team_members` joined with `rondo_club_teams` and `rondo_club_members`
2. Compares current team assignments against `rondo_club_work_history` table
3. For each member with changes:
   - Fetches current `work_history` ACF repeater from Rondo Club
   - Adds new team assignments (creates new rows in the repeater)
   - Ends removed assignments (sets `is_current: false`, `end_date: today`)
   - Only modifies sync-created entries (manual entries are preserved)
4. Sends `PUT /wp/v2/people/{rondo_club_id}` with updated `work_history` repeater
5. Skips members without a `rondo_club_id`

**Output:** `{ total, synced, created, ended, skipped, errors }`

**Important:** The work history sync only touches entries it previously created (tracked via `rondo_club_work_history` table). Manually added work history entries in Rondo Club are left untouched.

The quick sync combines roster assignments with `UnionTeams` and `ClubTeams`
from the latest member-search snapshot as a safety net. When a tracked team
name or code disappears, it resolves both old and current names to Rondo team
IDs. If the same ID is still present under another name, it removes only the
obsolete SQLite tracking alias (`replacedAliases`), preserving the current
work-history assignment. For example, dropping `O12-3` while `Club O12-3`
still resolves to the same team does not end that membership. An assignment
whose resolved ID is absent still follows the removed-assignment path above.
`test/work-history-reconciliation.test.js` covers this distinction.

Same-named teams (for example Saturday and Sunday AWC 4) never overwrite one another in lookup maps. Both names and codes must be unique, or the quick sync resolves the member against exactly one current Sportlink roster. Multiple matches are left to the detailed membership sync. Detailed membership records with `PublicTeamId` use that ID exclusively; an unknown ID remains external history rather than falling back to a current namesake.

### Step 4: Enrich Work History with Sportlink Dates

**Script:** `steps/submit-rondo-club-player-history.js`
**Function:** `runSync({ logger, verbose, force })`

The fast team-roster response used in step 1 does not expose the start and end dates of a team relation. This step immediately follows the quick work-history sync and:

1. Selects source-eligible tracked people through `getPlayerHistoryMembers()` and reads their Rondo work history in batches of 100 and compares current team/role pairs against the downloaded Sportlink rosters, using stable team IDs
2. Compares each member's current team signature with the last successful detail sync; an unmatched active Rondo role bypasses the unchanged-signature shortcut, even when the member has no current teams or work-history tracking rows
3. Fetches changed or unmatched memberships from Sportlink's member-details endpoint
4. Maps `RelationStart` and `RelationEnd` to the corresponding work-history row
5. Reconciles the existing row instead of creating a dated duplicate

Before mapping, `lib/team-membership-periods.js` preserves an explicitly `ACTIVE` relation with no `RelationEnd`, even when `SeasonDescription` names an older season. That label can refer to the season in which a continuing staff role started; it is not evidence that the role ended. This prevents current team assignments and dependent guest passes from disappearing. An import also repairs an earlier inferred end on the matching team, role and start date; replaying it performs no additional write.

For rows without an explicit active status, the normalizer interprets an empty `RelationEnd` using `SeasonDescription`. A recognized closed season such as `2025/'26` gets June 30, 2026 as its inferred end date. The cutoff follows Europe/Amsterdam. Explicit source end dates remain authoritative; current/future seasons, unrecognized seasons, and contradictory start dates are left unchanged. A continuing current-season copy with the same team, role, and start date takes precedence over an inferred historical end. Multiple historical copies retain the latest season. The normal reconciliation closes the existing current row and keeps unrelated and already ended history.

Sportlink's `Status: INACTIVE` takes precedence over an empty `RelationEnd`: the importer writes `is_current: false` and preserves the unknown end date. A status-only change is reconciled in place, retaining the team link and start date. Rondo excludes explicitly inactive undated roles from current team membership, counts, fee matching and staff views. Replaying the same source does not write again.

A missing membership panel, failed request, or malformed Sportlink response is an error, never an authoritative empty history. If an unmatched Rondo role cannot be found in verified Sportlink history, the sync preserves it and reports it for review. It never invents a termination date from absence alone. Committee roles remain outside this audit. Dated, open external player rows and duplicate current player/team/role rows also trigger a fresh detail check even when the roster signature is unchanged. Once an official end date is reconciled, the next run skips the unchanged member again. The audit runs as part of the weekly teams pipeline and every standalone history run.

Source eligibility requires both KNVB/Rondo IDs, a nonempty payload (`data_json != '{}'`) and no `retired_into_knvb_id`. Obsolete/retired mappings remain stored for recovery but are not fetched or audited against an active survivor; `--force` does not bypass this rule. Quarantine reasons and last-successful signatures are retained. A missing person restored by a fresh source import becomes eligible again.

Team-name and season whitespace is collapsed before matching and writing external-team history, including activity prefixes. Signatures use the same normalization as WordPress text storage, so repeated or forced imports do not append a duplicate merely because Sportlink used double spaces. Stable team IDs, roles and dates remain authoritative.

The standalone monthly player-history run remains a safety net, but new team assignments no longer wait for it before their dates appear in Rondo Club.

The membership reader reloads a missing panel once, then the player-history step
refreshes authentication and retries the strict read once. The full pipeline
passes its shared session through for this recovery and retains ownership of it.
If Sportlink explicitly says no person exists for the relation code, the reader
raises `ERR_SPORTLINK_MEMBER_NOT_FOUND` after the first failed panel load instead.
This is an identity problem to investigate, not an empty membership list or an
automatic quarantine. A persistent panel failure remains an error; failed reads
do not update work history or the successful-history signature.

**Output:** `{ total, downloaded, synced, created, reconciled, skippedUnchanged, skippedQuarantined, errors }`

## Field Mappings

### Sportlink → Rondo Club Teams

| Rondo Club Field | Sportlink Source | Notes |
|---|---|---|
| `title` | `TeamName` / `Name` | Post title |
| `acf.publicteamid` | `PublicTeamId` | Sportlink team identifier |
| `acf.activiteit` | `GameActivityDescription` | "Veld" or "Zaal" |
| `acf.gender` | `Gender` | Mannen→male, Vrouwen→female, Gemengd→skipped |

### Sportlink → Rondo Club Work History

The ACF `work_history` is a repeater field on person posts:

| Repeater Field | Source | Notes |
|---|---|---|
| `team` | `rondo_club_teams.rondo_club_id` | WordPress post ID of the team |
| `job_title` | `role_description` or fallback | "Speler", "Keeper", "Trainer", "Staflid" |
| `is_current` | Computed | `true` if currently on team |
| `start_date` | `RelationStart` from member details | The quick roster step may temporarily use today; the detail pass immediately replaces it with Sportlink's date |
| `end_date` | `RelationEnd` from member details | Empty while current |

## Database Tables Used

| Database | Table | Usage |
|---|---|---|
| `rondo-sync.sqlite` | `rondo_club_teams` | Team → WordPress ID mapping + metadata |
| `rondo-sync.sqlite` | `sportlink_team_members` | Raw team roster data from Sportlink |
| `rondo-sync.sqlite` | `rondo_club_work_history` | Tracks which work_history entries sync created |
| `rondo-sync.sqlite` | `rondo_club_members` | KNVB ID → Rondo Club ID lookup (for work history) |

## CLI Flags

| Flag | Effect |
|------|--------|
| `--verbose` | Detailed per-team/per-member logging |
| `--force` | Skip change detection, sync all teams and fetch player history for every member |

## Error Handling

- Team download failure allows cached team updates but never cleanup; standalone submission without fresh source IDs also skips cleanup
- Failed or incomplete roster responses preserve cached members; authentication recovery retries one complete page at most once
- Individual team sync failures don't stop the pipeline
- Work history sync skips members not yet in Rondo Club (counted as `skipped`)
- Player-history detail sync skips unchanged members and reports quarantined or failed Sportlink detail records
- All errors collected in summary report

`test/team-download-auth.test.js` covers SPA recovery after a 401, exact GET matching, one relogin per page, shared-session ownership, persistent failures, 403/500 handling, visible expiry versus plain timeouts, roster cache preservation and re-reading both roster responses after relogin.

## Source Files

| File | Purpose |
|------|---------|
| `pipelines/sync-teams.js` | Pipeline orchestrator |
| `steps/download-teams-from-sportlink.js` | Sportlink team scraping (Playwright) |
| `steps/submit-rondo-club-teams.js` | Rondo Club team API sync |
| `steps/submit-rondo-club-work-history.js` | Rondo Club work history API sync |
| `steps/submit-rondo-club-player-history.js` | Sportlink relation-date enrichment and reconciliation |
| `steps/prepare-rondo-club-teams.js` | Team data preparation |
| `lib/rondo-club-db.js` | SQLite operations |
| `lib/rondo-club-client.js` | Rondo Club HTTP client |
| `lib/sportlink-login.js` | Sportlink authentication |

## Player-history cleanup safeguards

`lib/player-history-cleanup.js` reconciles stale external player labels only against exact Sportlink display labels (including playing day and season), role and start date. A name alone never identifies a retired team. Ambiguous source mappings remain unchanged. An external fallback for a disappeared club ID is suppressed only when the exact ended linked period already exists.

Duplicate plain open player rows collapse only when a single dated current source stint is represented. Distinct periods, descriptions, explicit external rows, other roles and namesake teams are preserved. Quick roster reconciliation prefers the matching role on a team before a saved repeater index, so a player/coach combination does not select the wrong row after reordering. Both quick and detailed history writes abort when the existing Rondo `work_history` cannot be read as an array. `test/player-history-cleanup.test.js` covers these boundaries and replay stability.
