---
title: Account switching
description: Parents can open their minor children’s accounts through a confirmed shared mailbox and return within the switched session.
---

Parents can open the accounts of their linked children under eighteen from **Wissel van account** at `/wissel-account`. Parent and child must share the exact confirmed email address, in either email field. A shared mailbox alone does not make an unrelated person, partner or adult child eligible.

The sidebar shows the link when `GET /rondo/v1/user/me` returns `can_switch_accounts: true`. Demo users do not see it. This flag signals an eligible minor child on a shared address, or a return path to the parent in a switched session. It does not grant access or reveal names.

## Proving mailbox access

Rondo shows names only after you prove access to that exact mailbox. A password login or a contact email alone does not prove this.

Without proof, choose one of your shared email addresses and **Bevestig per e-mail**. The request uses the existing activation rate limits per address and IP. Its named Magic Login button returns to `/wissel-account`. Rondo binds the login token to the address that receives it and uses that binding once, after a valid login. Sending a message alone never proves access.

Mailbox proof remains valid after logout and later password logins, while the address and person-account link stay valid. `rondo_switch_verified_mailbox` user metadata stores the exact normalized email and linked person ID. Proof from the current session can also fill this record. Each use still needs a live WordPress cookie session.

Successful activation also saves this proof. So does exchanging an activation link for an existing parent's login link, or confirming a change to your own primary email. For users without a switcher record, Rondo can reuse dated OIDC email proof stored as `activation`, `profile_email_change` or `oidc_email`. It skips old `magic_login` records: those could assume the primary address without proof of access to the mailbox that received the link.

Proof of a secondary address grants access only through that address. It does not grant access through another mailbox on the same profile. Removing the address clears saved proof and proof in all sessions, even if you restore the address later. Changing the linked person also clears proof. Other contact changes keep proof valid while that address stays linked.

## Switching accounts

The parent’s chooser lists their own account and eligible children matching the confirmed address. Children must have a current `child` relationship, be published and non-former, and meet [account activation](/features/account-activation/) eligibility. A valid, non-future birthdate must establish an age under eighteen on the current date in the WordPress timezone; missing or invalid dates exclude the child. Existing accounts must link bidirectionally to the person, have the `read` capability, and have no pending guardian claim. All matching minor children are included, without a twenty-person limit.

**Wisselen** rechecks the source mailbox, target membership, account links and Magic Login rules before it changes the logged-in user. Rondo ends the current session and starts one for the target user with the same expiry. The new account has its own permissions and REST nonce. Switching again does not extend the session.

**Account aanmaken** immediately provisions only the selected eligible child without an account and opens the existing password setup page. It does not open a shared-mailbox identity picker or change the parent’s current session. Eligibility is checked again before provisioning.

The child session stores the original parent’s person and user IDs in `rondo_switch_parent`. In that browser session, the chooser offers the current child and **Terug naar mijn account**. It permits only a return to the original parent; reaching another child requires returning first. The parent’s account link and eligibility are rechecked. This return path is not copied to the child’s other sessions or persisted as mailbox proof on the child account. A fresh child login does not inherit it. Parents with multiple eligible mailboxes can choose **Ander e-mailadres bevestigen**.

After a successful response, the frontend cancels and clears TanStack Query data and deletes the old `api-cache`. It then opens the returned URL. Before switching an existing account, it unregisters the old service worker. The next app startup registers the current worker. A `rondo-account-changed` storage event reloads other open tabs when local storage is available. The [REST session recovery guard](/architecture/frontend/#api-client) also handles requests from an old identity.

All `/wp-json/` responses now use Workbox `NetworkOnly`, preventing private API data from being reused across accounts. Static asset caching remains separate.

## REST API

All routes use `/rondo/v1/user/account-switcher`. They require a logged-in user; switching proof additionally requires a valid cookie session. Use the session's `X-WP-Nonce` for WordPress REST cookie authentication.

| Method | Suffix | Input | Result |
|--------|--------|-------|--------|
| `GET` | none | none | `available`, `verified`, `email`, `emails`, `accounts` |
| `POST` | `/verify` | `email` | `{ "sent": true }` |
| `POST` | `/switch` | positive integer `person_id` | `redirect_url` for the target account |
| `POST` | `/activate` | positive integer `person_id` | provisions the selected child and returns a password setup `redirect_url` |

Status responses send `Cache-Control: no-store, private`. Each account entry has `person_id`, `name`, `current` and `active`; `accounts` is empty until mailbox proof is valid. `emails` contains only the parent’s addresses with eligible minor children. In a switched child session, status instead returns `available: true`, `verified: true`, `email: ""`, `emails: []` and the current child plus original parent. Verification and activation are unavailable in that session.

A denied action returns HTTP 403 `rondo_switch_forbidden`. Verification throttling returns HTTP 429 `rondo_switch_rate_limit`; mail failure returns HTTP 502 `rondo_switch_mail_failed`. Activation-service errors carry HTTP 409. Invalid route arguments return HTTP 400, and logged-out requests return HTTP 401.

## Code and tests

`Rondo\Users\AccountSwitcher` owns proof, eligibility and session replacement. `Rondo\REST\AccountSwitcher` registers the routes; `src/pages/AccountSwitcher.jsx` implements the chooser.

`tests/Wpunit/AccountSwitcherTest.php` covers exact primary and secondary mailboxes, persistent confirmation, revocation across sessions, exclusion of unrelated people and adult or unknown-age children, selected-child provisioning, and session-only return to the parent. It also checks target permissions, nonce replacement, unchanged expiry, invalid links, expired sessions, token replay, rate limits, mail failure and more than twenty matching minor children.
