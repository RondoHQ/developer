---
title: Daily Sync overview
description: Sportlink authentication counters and pipeline results grouped by Amsterdam calendar day.
---

The authenticated dashboard page `/dagoverzicht` combines Sportlink sign-in
counters with tracked pipeline results. It defaults to today, accepts
`?datum=YYYY-MM-DD` for a valid date from 2000 through today, and offers seven-day
navigation. Invalid and future dates return HTTP 400. Calendar boundaries and
run start times use `Europe/Amsterdam`, including daylight-saving transitions.
This page does not automatically refresh.

## Authentication events

`lib/sportlink-auth-log.js` appends event time, category and calling script to
`logs/sportlink-auth-YYYY-MM-DD.jsonl` with file mode `0600`. Tokens, credentials
and member data are not included. `npm run sportlink:logins` displays the latest
31 recorded days without signing in to Sportlink.

Only completed direct-API and browser credential logins count as **Sportlink-logins**.
Failed login attempts, cached-session reuse, token refreshes and club-selection
recovery have separate counters. A reused browser session is accepted only after
the SPA reaches a visible dashboard or login state; navigation alone cannot
establish reuse. Parallel missing-club errors share one recovery; later losses
within the same access token can be recovered again. Each original call retries
club recovery at most once.

A dash means no authentication record is available. Malformed JSONL lines flag
the day as incomplete while preserving readable events. Registration started on
24 December 2026 at 09:33 local time; earlier logins are not reconstructed.
These are event counts rather than unique-account counts.

## Pipeline results

The page reads this club's tracked runs from `dashboard.sqlite`, groups them by
their Amsterdam start date and shows the latest run plus expandable history.
Failures, partial outcomes and nonzero failed counts flag issues. Links open
individual run details. Results come from domain summaries, so downloads and
intermediate processing do not inflate write totals. Daily totals can count the
same entity again when several runs change it.

Reverse-sync checks appear only after an observed response from Sportlink or its
identity provider. The response need not be successful: contact followed by an
authentication error still counts. The first contact immediately sets
`summary_json.sportlinkContact=true`, including for a running job; completion
and crash summaries preserve that flag. Idle checks remain in ordinary pipeline
history. Older reverse runs without the flag qualify only when their summary
has `synced > 0`; unknown historical contact is not invented.

Run retention still applies, so this page is an overview of retained runs, not a
permanent audit archive. See [operations](/sync/operations/) for run retention,
and [HTTP clients](/sync/direct-http-clients/) for authentication/fallback behavior.
`daily-overview`, `sportlink-auth-log`, `sportlink-session` and run-tracker tests
cover date boundaries, permissions, retained outcomes and reverse contact.
