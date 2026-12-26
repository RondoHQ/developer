---
title: Concurrency controls
description: Database and filesystem locks for duties, contribution rebuilds and role storage.
---

Rondo uses separate lock scopes for read-modify-write operations. A lock serializes
its protected operation; it does not make a sequence of WordPress writes a database
transaction or replace permission, identity and revision checks.

## Database named locks

`Rondo\Core\DatabaseLock::run(name, wait_seconds, work, busy)` uses MySQL
`GET_LOCK` on the current WordPress connection. Names are hashed with the database
name and site table prefix, so sites on the same database server do not collide.
A held lock is rejected when recursively requested by the same PHP request.
`finally` releases it after success or exceptions; a terminated connection also
releases ownership. No stale option needs to be removed.

| Operation | Scope | Contention behavior |
| --- | --- | --- |
| Shift assignment/cancellation and other protected shift changes | `shift-{id}` | Wait for the caller's timeout, then HTTP 503 `shift_busy` |
| Volunteer proposal generation/editing/publication | `volunteer-planner` | No wait; return the existing busy-proposal error |

Shift work refreshes the metadata cache after acquiring its lock and rechecks
capacity/status. Planner publication also retains revision checks and the
per-shift lock. `DatabaseLockTest` exercises another connection, recursive calls,
exceptions and both consumers; `ShiftTransferTest` covers shift contention.

## Fee rebuild and role storage locks

Fee rebuilding uses `FeeCache::with_rebuild_lock()` with the existing
`MolliePaymentLinks::acquire('fee-cache')` filesystem-lock helper. Nested fee reads
share the held lock. It is separate from the MySQL helper above. Missing ownership
or failed storage raises an error; the explicit REST recalculation returns HTTP
503 `fee_rebuild_failed`. Completed batch caches can be reused after interruption.
See [fee cache rebuilds](/features/membership-fees/#fee-cache-rebuilds).

`UserRoles::change_roles()` uses a separate site-specific filesystem lock. It
reloads the stored WordPress roles, applies the full change in memory and stores
at most one roles-option update. Nested operations share that scope. An outside
role edit detected before storage is preserved; failed writes or exceptions
restore the in-memory role state. The upgrade version advances only after
successful storage, allowing a later request to retry.

The capability-matrix endpoint returns HTTP 500 `roles_not_stored` when storage
fails. FreeScout role-access callbacks run after successful storage. Code-defined
roles retain their in-memory-only behavior. `RoleStorageTest` covers one-write and
unchanged saves, retries, rollback and concurrent external changes.
