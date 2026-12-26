---
title: Host security and integration identities
description: Administrator authentication, scoped Sync access, integrity checks and external audit collection.
---

Club ships its authentication policies as managed MU plugins. Host monitoring and
audit collection live in `rondo-sync/ops/security`; installed copies run independently
of the application checkout. Review these scripts before installing them as root.

## Administrator browser login

`rondo-admin-two-factor.php` requires the WordPress Two Factor flow for accounts
with the `administrator` role, including demo administrators. An available,
enabled TOTP provider keeps precedence; otherwise the policy enables email codes.
The Two Factor plugin must be installed and configured. Administrator Magic Login
links are blocked, and newly issued browser cookies require a session marked with
both `two-factor-login` and `two-factor-provider`. Application passwords use their
separate authentication flow.

The demo showcase keeps ordinary outgoing mail blocked. Its email-code hook can
send only the administrator's eight-digit code through `/run/rondo-demo-code.sock`.
The socket is restricted to the demo group; each activated service runs as
`rondo-sync`, checks the single operator address pinned in
`/etc/rondo-security-recipient`, and uses a fixed message template. Demo receives
no Lettermint credential. The relay uses Lettermint 3's `sendingToken` and a fresh
`emails.compose()` builder and requires provider acceptance. Check this socket,
recipient pin and provider when restoring demo access.

## Sync service identity

The WordPress account named `rondo-sync` has no standing administrator role.
`rondo-sync-origin.php` checks the application password named `rondo-sync`, or
the UUID pinned by `RONDO_SYNC_APP_UUID`, against `RONDO_SYNC_SOURCE_IP`.
It uses the verified `REMOTE_ADDR`; PHP does not trust forwarding headers itself.
Configure trusted proxy networks in nginx before relying on that address.

`rondo-sync-service.php` requires the configured UUID for that account and matches
the complete REST method and route against an allowlist. It rejects interactive
login, password resets and Magic Login. Allowed operations cover member/team/
committee/discipline synchronization, season creation, photo jobs, parent and
profile-change callbacks, onboarding, sponsors and Twelve imports. Settings,
plugin management, user creation and arbitrary REST requests remain denied.
The allowlist does not establish that a route is registered.

Capabilities are supplied only during the approved request callback and cleared
afterwards. This includes machine-only `manage_options` checks for member reads
and callbacks, upload permissions, domain capabilities and season assignment.
Early REST dispatch supplies only team/committee section access after verified
application-password authentication. No administrator capability is persisted.

The opposite direction, Club calling Sync, requires both `SYNC_API_KEY` and the
exact `SYNC_API_SOURCE_IP`; see [Web API authentication](/sync/web-api/#authentication).
Update both address bindings when moving hosts, then verify actual authorized
reads and scheduled outcomes. `ops/security/verify-sync.php` checks registered
write permission callbacks without invoking their write handlers. It requires
sample records and cannot prove delivery or detect an absent allowlisted route.

## Minute security monitor

The root-owned `/usr/local/libexec/rondo-security.py` runs through
`rondo-security.timer` every minute. Account inventory and file reads run as the
production site user. Application code and its environment are never loaded as
root. Keep the installed script and parent directories root-owned, and preserve
`/var/lib/rondo-security/state.json` during upgrades.

The monitor samples production administrator IDs and application-password UUIDs,
and reads categorized nginx events from `/var/log/nginx/rondo-security.log`.
New accounts/credentials, rejected integration authentication and sensitive HTTP 2xx
responses enter the immediate alert path. Events reversed between minute samples
can be missed. Repeated immediate alerts are grouped for fifteen minutes;
undelivered counts remain pending for retry.

Blocked sensitive-file requests retain minute-by-minute audit counts and queue
separately by site and Amsterdam calendar date. At or after 08:00 Europe/Amsterdam,
the first available run emails one **Daily security digest** for completed days
with activity. Empty days generate no email. Failed delivery preserves the queue;
immediate alerts run first. Migration seeds already audited blocks from the
current day up to the saved current-log cursor without auditing them again.

The dedicated nginx log contains timestamp, host and category, without request
parameters or Authorization headers. Normal access logs remain local for detailed
investigation. The nginx deny snippet blocks configuration copies, SQL/SQLite
dumps, backup folders and editor backups. Keep deny patterns and event categories
aligned. Keep `wp-config.php` private and backups outside document roots.

### File integrity and trusted releases

Approximately every five minutes, the Python 3.11+ scanner inventories PHP-like
files, `.htaccess`, `.user.ini`, owners, modes and link targets across production,
including uploads. It follows only the designated active Club release link.
`integrity.json` holds the reference; `changes.json` holds changed paths. Alerts
contain counts. Establish or replace a baseline only after independently reviewing
the installed core, plugins and release; a baseline command trusts the current files.

Production CI signs its outgoing release ID and file-inventory digest after health
checks. The monitor verifies the adjacent release signature against the pinned
CI public key in `/etc/rondo-security-signers`, including expected owner and file
modes. Only a newer release less than thirty minutes old is eligible, allowing
one minute of clock skew and a short wait for signing to finish.

Verified theme and managed MU-plugin changes advance only their part of the
baseline and retain audit counts without routine email. Concurrent changes to
runtime secrets, certificates or other WordPress paths still alert. Invalid or
missing signatures, mismatches and rollbacks follow the ordinary alert path.
See [deployment](/architecture/deployment/#atomic-release-activation).

A healthy run sends an empty heartbeat to the privately configured GlitchTip
endpoint only after inventory, log processing, any due file scan and due alert
delivery succeed. The host monitor uses a five-minute window with one missed
window; external detection can take another interval. Inspect the systemd journal,
pending alerts and the path report before declaring an alert resolved.

### Verified Dutch WordPress translations

Changed, already baselined Dutch core/plugin/theme PHP translations under
`wp-content/languages` can advance the baseline without routine email only when
owner and mode are unchanged (0644 or 0640) and the exact ZIP member matches the
official package for the installed version. Core/plugin PHP version headers must
still match the baseline; themes use `style.css`. Headers are read as the site
account without loading WordPress. A separate `nobody` process downloads bounded
HTTPS ZIPs from `downloads.wordpress.org` in memory without extraction or execution.

The journal records the path, version and digest, while `RONDO-AUDIT files_changed`
counts still reach the audit collector. New/removed files, symlinks, permission
changes, unsupported packages, unavailable downloads and byte mismatches keep the
normal alert path. A translation revision date alone never establishes trust.
`test_translations.py` and `test_watch.py` cover package matching, digest timing,
rotation, migration and failed-delivery retries.

## External audit collection

On srv1, the `rondo-audit` SSH account exposes only a root-owned forced exporter
to the pinned yolo1 source. It has journal access and no sudo permission. The
exporter accepts normalized records from trusted root security/SSH units only.
It exports event categories, account user IDs and SSH account categories/source
IPs; credential UUIDs, HTTP parameters and request bodies stay out of the stream.
For account events, the numeric value is the user ID rather than an event total.

On yolo1, a separate `rondo-audit` service pulls every minute with its own identity
and pinned host key. It initially reads one hour, overlaps later pulls by two
minutes and can catch up from available journal data for up to seven days. The
SQLite archive in `/var/lib/rondo-audit/events.sqlite` retains ninety days from
receipt. Repeated password changes at one timestamp retain occurrence numbers
across overlapping pulls. This is separate-host storage, not immutable storage.

Only successful collection with a source `check` at most six minutes old sends
the audit heartbeat. Its GlitchTip window is fifteen minutes. The collector and
GlitchTip share yolo1, so that host is a shared dependency. Check both timer
services and archive timestamps when collection stops.

Source coverage: `ops/security/test_watch.py`, `test_deployment.py`, `test_audit.py`,
`test/demo-code.test.js` and Club's atomic-release tests cover alert retries,
rotation, integrity boundaries, signed release handling and the relay contract.
