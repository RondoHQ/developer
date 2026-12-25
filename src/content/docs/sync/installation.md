---
title: "Installation Guide"
---

This guide covers setting up Rondo Sync from scratch on a fresh server.

## Prerequisites

### Server Requirements

- **OS:** Production uses Ubuntu 26.04 on srv1
- **Node.js:** Production runs Node 22.23.4 from `/usr/local/bin/node`
- **RAM:** 1 GB minimum (Chromium browser automation needs headroom)
- **Disk:** 2 GB free (for Node.js, Chromium, SQLite databases, photos, and logs)
- **Network:** Outbound HTTPS access to:
  - `clubweb.sportlink.com` (Sportlink Club)
  - `api.laposta.nl` (Laposta email marketing)
  - Your Rondo Club instance
  - Lettermint API (email delivery)
  - `nikki-online.nl` (Nikki contributions, if used)
  - Your FreeScout instance (if used)

### External Accounts

You'll need credentials for:

| Service | What you need | Where to get it |
|---------|--------------|-----------------|
| Sportlink Club | Username, password, TOTP secret | Club administrator |
| Laposta | API key, list ID(s) | Laposta dashboard -> Account -> API |
| Rondo Club | URL, username, application password | WordPress admin -> Users -> Profile -> Application Passwords |
| Lettermint | API token, verified sender email | Lettermint dashboard |
| FreeScout (optional) | API key, instance URL | FreeScout admin panel |
| Nikki (optional) | API key, URL | Nikki administrator |

## Server Setup

### 1. Install Node.js

Install the production Node version, then verify the binaries from the service account.

```bash
# Verify the Node and npm available to the runtime
command -v node
node --version
npm --version
```

### 2. Install System Dependencies

Provision the host libraries required by the locked Chromium build.
On srv1, Playwright 1.66.1 uses its compatible Ubuntu 24.04 x64 build via
`PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64`.

### 3. Clone and Install

Prepare `/srv/rondo-sync` for the `rondo-sync` service account, then clone
the repository there as that account. Run dependency and browser installation
from the checkout as `rondo-sync` so it owns the browser cache.

```bash
cd /srv/rondo-sync
npm ci
PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64 npx playwright install chromium
```

The repository's `.npmrc` sets `ignore-scripts=true` to use the native binaries
shipped in the locked argon2 and better-sqlite3 packages and avoid implicit
node-gyp rebuilds on production. Install the matching Playwright browser
explicitly before switching dependencies, and retain the previous browser for
rollback. Use Node 22 or newer and the committed lockfile.

### 4. Create Environment File

Create `/srv/rondo-sync/.env` with your credentials:

```bash
# Playwright on srv1
PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64

# Sportlink credentials
SPORTLINK_USERNAME=your-email@example.com
SPORTLINK_PASSWORD=your-password
SPORTLINK_OTP_SECRET=your-totp-base32-secret

# Laposta
LAPOSTA_API_KEY=your-laposta-api-key
LAPOSTA_LIST=your-primary-list-id
LAPOSTA_LIST2=                         # Optional second list
LAPOSTA_LIST3=                         # Optional third list
LAPOSTA_LIST4=                         # Optional fourth list

# Rondo Club
RONDO_URL=https://your-rondo-club-site.nl
RONDO_USERNAME=your-wp-username
RONDO_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
RONDO_PERSON_TYPE=person

# Email delivery
OPERATOR_EMAIL=operator@example.com
LETTERMINT_API_TOKEN=your-lettermint-api-token
LETTERMINT_FROM_EMAIL=verified-sender@example.com

# FreeScout (optional)
FREESCOUT_API_KEY=your-freescout-key
FREESCOUT_URL=https://your-freescout-instance.com

# Nikki (optional)
NIKKI_API_KEY=your-nikki-key
NIKKI_URL=https://nikki-online.nl

# Debug (optional)
DEBUG_LOG=false
```

The host volume that stores `.env` must provide encryption at rest. Restrict the
file itself to the sync service account as well:

```bash
chmod 600 /srv/rondo-sync/.env
```

The cron installer applies `umask 077` and enforces this mode automatically.
Cached browser sessions are stored with mode `0600` in a mode-`0700` directory.
Direct clients also write private caches: `data/sportlink-tokens.json` and
`data/sponsit-session-cache.json`. See [HTTP clients](/sync/direct-http-clients/)
for expiry, credential variables and transport selection. Chromium is still
required for browser fallback and the browser-based integrations.

### 5. Verify Installation

Run a test download to confirm Sportlink credentials work:

```bash
node steps/download-data-from-sportlink.js --verbose
```

This should:
1. Launch headless Chromium
2. Log into Sportlink Club
3. Handle TOTP 2FA
4. Download member data
5. Save results to `data/laposta-sync.sqlite`

If it fails, check:
- Credentials in `.env` are correct
- TOTP secret is the base32 secret (not the QR code URL)
- Chromium dependencies are installed (step 2)

### 6. Initial Full Sync

Run a full sync to populate all databases and downstream systems:

```bash
# Run the full sync (all pipelines)
node pipelines/sync-all.js --verbose
```

This takes a while on first run because:
- All members need to be created in Rondo Club (not just updated)
- All teams and commissies need to be created
- All photos need to be downloaded and uploaded
- All member birthdates need to be synced

Subsequent runs are much faster due to hash-based change detection.

### 7. Install Editable Schedules

Set up automated scheduling:

```bash
npm run install-cron
```

Run the installer only on the sync server as `rondo-sync`. It prompts for missing Lettermint configuration, imports recognized existing pipeline timings, preserves unrelated cron jobs and existing UI edits, and writes a private crontab backup. The ten editable jobs become one minute dispatcher; Twelve retains its separate hourly check. Unknown or ambiguous legacy entries stop migration.

Manage timings and enable switches through **Beheer → Sync schedules**. See [Editable Sync Schedules](/sync/schedules/) for defaults, validation, migration and DST behavior; `crontab -l` now shows the dispatcher rather than each pipeline's timing.

Protected programmatic routes additionally need `SYNC_API_SOURCE_IP` (Club's
verified egress IP) and `SYNC_API_KEY`. Club needs the reciprocal
`RONDO_SYNC_SOURCE_IP` and application-password UUID binding. See
[Web API authentication](/sync/web-api/#authentication) and
[service identities](/architecture/security/#sync-service-identity).

## Directory Structure After Install

```
/srv/rondo-sync/
├── .env                          # Credentials (not in git)
├── data/                         # SQLite databases (created on first run)
│   ├── laposta-sync.sqlite       # Laposta sync state
│   ├── rondo-sync.sqlite       # Rondo Club sync state
│   ├── nikki-sync.sqlite         # Nikki sync state
│   └── freescout-sync.sqlite     # FreeScout sync state
├── photos/                       # Downloaded member photos
├── logs/                         # Sync logs
│   └── cron/                     # Cron-specific logs
├── .sync-*.lock                  # Flock lock files (per sync type)
├── node_modules/                 # Dependencies
├── lib/                          # Shared modules
├── scripts/                      # Shell scripts and utilities
├── docs/                         # Documentation
└── *.js                          # Sync scripts
```

## Updating

To deploy code updates, run these commands as `rondo-sync` on srv1:

```bash
cd /srv/rondo-sync
git pull --ff-only
npm ci  # Only needed if dependencies changed
```

## Rondo Club Requirements

The Rondo Club site needs:

- **ACF Pro** plugin for custom fields and REST API integration
- **Rondo Club theme** with custom post types: `person`, `team`, `commissie`, `discipline_case`
- **REST API** enabled with `show_in_rest` on all custom post types and ACF field groups
- **Application Passwords** enabled for the sync user
- Custom endpoints provided by the Rondo Club theme:
  - `GET /wp-json/rondo/v1/people/filtered` (for VOG-filtered volunteers)
  - `POST /wp-json/rondo/v1/people/{id}/photo` (for photo uploads)
  - `GET /wp-json/rondo/v1/current-season` (for discipline cases)

## Troubleshooting

### Chromium won't start

```
Error: browserType.launch: Executable doesn't exist
```

Repeat the [Chromium install command](#3-clone-and-install) as `rondo-sync` to install the browser for that account.

### TOTP authentication fails

- Ensure `SPORTLINK_OTP_SECRET` is the **base32 secret key**, not the full otpauth:// URL
- Check that the server's clock is synchronized (TOTP is time-sensitive):
  ```bash
  timedatectl status
  ```

### Duplicate entries in Rondo Club

This happens when sync runs from multiple machines (each has its own SQLite database with different `rondo_club_id` mappings). **Always sync from the production server only.**

To clean up duplicates:
```bash
node tools/delete-duplicates.js --verbose      # Dry run
node tools/delete-duplicates.js --apply         # Actually delete
```

### Sync reports not arriving

Check Lettermint credentials in `.env` and verify the sender email is verified in the Lettermint dashboard.

### Lock file prevents sync

A lock file can remain after a process exits. Check for a live holder before
recovering the job. See [Troubleshooting](/sync/troubleshooting/#lock-file-prevents-sync).
