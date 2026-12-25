---
title: Backup monitoring and recovery verification
description: Independent freshness checks and monthly isolated restores of srv1 backups on the mini.
---

The mini pulls srv1 into an encrypted restic repository every six hours at
00:30, 06:30, 12:30 and 18:30 Europe/Amsterdam. srv1 cannot access that repository
or its password. The export covers production/demo WordPress files and private
storage, credentials, deployed themes, Sync code/configuration/photos/data and
host configuration. Dependencies, caches, logs and old releases are excluded.

MySQL dumps use separate consistent transactions; SQLite exports use the online
backup API with integrity checks, including committed WAL data. This provides
individually consistent databases, not one globally atomic application snapshot.
The mini checks the export digest before encryption and removes its plaintext
incoming copy. Detailed export and recovery procedures remain in
`rondo-sync/ops/backups/README.md`.

## Independent freshness watcher

`club.rondo.backup-watch` runs `heartbeat.py` at login and every fifteen minutes,
independently of the backup pull. The private backup directory is
`~/Library/Application Support/Rondo Backup/`; it contains `status.json` and the
restic `repository`. Scripts live under `~/.local/lib/rondo-backup/` and private
configuration under `~/.config/rondo-backup/`.

The watcher requires status `success` or `running`, a valid completed snapshot ID
and `last_success_at` less than eight hours old. A running backup may use the
preceding successful snapshot. Failed status, invalid/unreadable data, a stale
snapshot or an offline mini suppresses the backup heartbeat. The private endpoint
path is stored in `~/.config/rondo-backup/heartbeat` with mode `0600`; requests
are empty HTTPS POSTs to the fixed `errors.rondo.club` host.

The **Rondo Backup freshness** monitor uses a one-hour heartbeat window. Detection
therefore follows the eight-hour freshness limit plus the external monitor's
window and check timing. The launch agents need the mini online and its user
login session available. Check `club.rondo.srv1-backup`, `club.rondo.backup-watch`,
their logs and the last successful snapshot before treating an alert as resolved.

## Monthly isolated restore

`club.rondo.restore-check` checks at login and daily at 03:15 local time. After
one successful verification it skips the rest of that calendar month; failures
retry at the next invocation. `restore_check.py` takes a separate nonblocking
lock and requires a completed snapshot less than eight hours old.

The verifier restores that encrypted snapshot with restic's verification enabled
into a private temporary directory. It checks the archive/export digests,
SQLite integrity and database count, then both MySQL dump digests. Both WordPress
dumps are imported into a disposable MySQL 8.4 container using the mini's
`colima-dev` Docker context. The image must already exist locally. The container
has no network, no host mounts and a memory-backed data directory. Table counts
and both sites' `home`/`siteurl` values must match. No application is started and
production is not contacted.

Allow the checker to finish so it can remove its container and private temporary
files. `restore-check.json` records outcome, timestamps, snapshot prefix, SQLite
count and WordPress table counts. A successful check establishes those recovery
properties; it does not exercise browser workflows, email or production cutover.

The fifteen-minute watcher independently sends the **Rondo restore verification**
heartbeat only for a successful report less than thirty-two days old, with a
nonzero SQLite count and both WordPress database results. Its private endpoint
is `~/.config/rondo-backup/restore-heartbeat`, mode `0600`, with a one-hour monitor
window. A restore failure suppresses this heartbeat while ordinary backup
freshness can continue. Check launchd, free disk space, Colima, the local MySQL
image, repository access and the report before retrying.

Keep repository credentials in the private recovery location outside Git.
Recover into a private directory and disposable databases before planning a
production restore. Source tests in `ops/backups/tests/test_heartbeat.py` and
`test_restore.py` cover stale/future timestamps, failed reports and isolation
flags; they are separate from successfully restoring a real snapshot.
