---
title: "Scoped read models and caches"
---

Rondo Club uses compact read models for directories, navigation, finance and rosters. WordPress posts and native fields remain authoritative. These models reduce repeated reads; they do not grant record or field access.

## Native field reads

`NativeFieldStorage::read_fields()` reads multiple fields from one metadata snapshot. `read_post_columns(context, ids, names)` reads selected stored, non-repeating fields for an already authorized set of posts. `post_meta_snapshot()` returns raw WordPress-shaped metadata without publishing a partial post-meta cache. Duplicate keys retain WordPress's first-value behavior. Snapshots split ID sets into batches of at most 1,000. Metadata filters and failed snapshot queries fall back to normal WordPress reads. Repeater saves discard a possibly stale metadata snapshot before comparing rows and write scalar children/counts in their stored text form, allowing unchanged rows to remain untouched. Unset internal registered post meta now reads as an empty PHP value rather than a registered default; REST boolean formatting remains false.

`Registry::resolve()` indexes canonical names, storage names and field keys per site/context for the request. `Registry::reset()` clears the index after dynamic field changes; ambiguous aliases still fail. REST reads continue through `RestFields` for field visibility and wire formatting.

`RepeaterKeys` expands numbered metadata keys for indexed comparisons, using the largest stored repeater count. Missing or oversized counts (over 256) retain the pattern-query fallback. `WorkHistory::positions_by_person()` reads selected position columns for a pre-scoped ID set. These helpers select candidates; callers must still check current roles and access.

## Derived roster index

`RosterIndex` stores `_rondo_roster_v1` on each person as rows of entity ID, player/staff classification and end date. `work_history` remains the source of truth. Team/committee counts deduplicate people per entity, prefer player classification when both roles exist, exclude former members and evaluate end dates against the club-local day. An explicitly inactive role without an end date is excluded.

Missing index entries read through immediately. The single-event `rondo_fill_roster_index` cron fills missing entries in batches of at most 100 scheduled IDs, processing 50 people at a time. It does not persist plugin-filtered data. Changes to the repeater count or numbered team, current flag, end date or job title delete the derived entry; a concurrent history change during filling also discards it.

Mijn team uses the index to discard expired candidates before reading full profiles. It then checks complete current positions, including start dates, and retains per-team contact permissions. Parent contacts from a coach-authorized team must never appear in another team's name-only roster. See [Mijn team](/features/my-team/).

## Aggregate cache boundaries

| Cache | Scope and lifetime | Freshness |
| --- | --- | --- |
| `rondo_person_aggregates` | Current viewer, exact visible IDs and date/settings context; five minutes | Relevant membership, VOG and job-title metadata rotates the generation |
| `rondo_roster_counts` | Viewer and local day; five minutes | Relevant roster metadata and person publication/type/deletion changes rotate its own generation |
| `rondo_fee_counts` | Viewer, visible IDs, season, local/UTC day and fee rules; five minutes | Post changes, changed rules and overnight role expiry change the salt |
| `rondo_fee_rows` | Same scoped context, compact contribution rows; one minute | Post changes also invalidate Nikki amounts |
| `rondo_directory_v1` | Viewer, prepared query, selected columns and current field visibility; one minute | Post/taxonomy generations and local day change the salt |
| `rondo_discipline_v1` | Viewer, capabilities, locale, parameters and charging exemptions; five minutes | Post/taxonomy generations change the key; age-group-scoped viewers bypass this cache |
| `rondo_person_derived` | Named derived result and explicit context; five minutes | Relevant person/team/committee changes, local/UTC day, staff/player/excluded role settings and VOG-exempt committees change the salt |

Directory caching applies only to the common basic columns. Custom fields, contact details, shift progress and metadata-filtered values use the live serializer. Person aggregates also bypass caching when metadata filters are active. Never reuse these caches as authorization decisions.

With a persistent object cache, board login schedules a one-off aggregate refresh after one second; opening the workspace schedules one after four minutes if none is pending. `rondo_refresh_board_counts` checks the user's current board context and capabilities, refreshes membership/VOG aggregates only, and restores the previous current user. Personal tasks, contacts and permissions remain live.

## Shared person-derived results

`Rondo\Core\PersonDerivedCache::remember(name, context, compute)` stores array results in `rondo_person_derived`. Cross-request reuse requires a persistent object cache. Context must include every dependency outside its salt, including viewer identity or the exact authorized IDs when the result depends on access. Authorization is checked on each request; cached calculations never grant visibility.

Volunteer exemption partitioning uses season and eligibility units as context. `VolunteerExemptionResolver::resolve_units()` shares batched exemption results across obligations, shift progress and planner contexts, using each unit's kind, person IDs and trigger IDs. Assignment candidates still require all unit members to be viewable. Role-engagement statistics first query the current viewer's visible people, then cache counts for that exact ID list. Volunteer no-email checks share their derived candidate IDs.

The full fee list, as well as compact views, screens stored fee calculations before loading the required name/Nikki/former-member columns in batches. IVA and no-email lists read selected metadata keys. Relationship-quality checks read relationship columns and birthdate/age-group snapshots instead of priming every person's complete metadata, falling back to regular reads when metadata filters or snapshot failures require it.

`PersonDerivedCacheTest` verifies reuse and invalidation after person metadata, trash and role-setting changes. `RelationshipQualityCheckerTest` compares batched results with the metadata-filter fallback. Existing role-expiry and permission checks still apply to consumers.

## Selected person columns and invalidation

`PersonColumns::with(ids, fields, compute)` makes selected person fields available to a read-only calculation in 500-person batches. `shared(compute)` lets nested eligibility, exemption, progress and statistics calculations reuse columns. Reads outside the active scope use the ordinary field/meta APIs. Supported repeater projections load only required children, with normal-reader fallbacks for oversized repeaters, metadata filters and failed snapshots. Request-local columns are cleared at the outer boundary; a changed person-derived version forces a fresh nested read.

`VolunteerCacheInvalidator` loads on all requests and observes stored metadata plus person/team/committee creation, meaningful changes, status transitions and deletion. It advances the person-derived generation and invalidates VOG requirements. Known unrelated fields, fee caches and modification-date-only touches preserve these results; unknown person keys invalidate conservatively. Shift writes separately invalidate obligation progress. That progress shares one five-minute cache per complete unit set and season, keyed by both person and shift generations.

`CacheGeneration` keeps markers in the persistent object cache when configured, otherwise in an option. Calculations capture their generation before reading so a result finishing after a concurrent change cannot become the new current result. Local and UTC date rollover remain part of person-derived freshness.

`KaderlijstCache` owns roster generation changes outside REST controllers. Relevant person metadata, including direct writes, invalidates every scope; private rows and known unused fields are skipped. Person publication/type/deletion changes also invalidate Kaderlijst and roster counts. `RosterIndex` drops its per-person entry before advancing count freshness. Counts no longer invalidate for unrelated person metadata.

The without-team directory filter reads only team/title/current-position columns and caches candidate IDs against role settings and the posts generation for one hour. The caller still applies viewer access. Birthday digests select upcoming dates before loading authorized profiles and thumbnails. Feedback revisions batch approved comments, and clothing/coordinator lists prime related posts. Room queries preselect overlapping days, then check exact times and re-read without query caching under the room lock.

`VolunteerInvalidationTest`, `RosterInvalidationTest`, `MetadataPrimingPerformanceTest` and `NativeFieldStorageTest` cover selected reads, relevant/unrelated changes, date boundaries and metadata-filter fallbacks. See [concurrency controls](/architecture/concurrency/) for write locks and [fee rebuilds](/features/membership-fees/#fee-cache-rebuilds) for the separate finance batch reader.

## Regression coverage

The source tests include `NativeFieldStorageTest`, `DynamicFieldsStoreTest`, `InactiveWorkHistoryTest`, `MyTeamTest`, `BoardDashboardTest`, `SidebarCountsTest`, `DisciplineListTest` and directory contract tests. They cover metadata filters, edits, role expiry without writes, permission revocation, complete pagination, compact payloads and financial totals. Frontend tests cover bounded reference batches and refreshing only on a running-to-done bulk invoice transition.

## Related-record batches and ticket totals

Shift serializers use `ShiftAssignments::prime_related()` to batch-load duty types and assignees; statistics can request post records without person metadata. Finance, sponsor and role views prime related posts before serialization. Tournament assignment options read compact current positions and former-member flags first, then resolve accounts and contact fields only for eligible staff. Stored tournament assignment rows can be checked without resolving contact details. `WorkHistory::POSITION_COLUMNS` shares the current-role column selection with VOG checks.

Ticket inventory and station counts share the `rondo_ticket_totals` object-cache group, salted by WordPress's posts generation and stored for one hour. Inventory locking refreshes that generation before stock checks. Station responses expose only entrance or locker totals. `MetadataPrimingPerformanceTest` covers bounded cold-query counts for exemptions, admissions, invoice statistics and tournament staff; see [ticket sales](/features/ticket-sales/) for the inventory contract.
