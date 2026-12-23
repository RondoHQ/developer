---
title: "Events and Ticket Sales"
---

Rondo Club sells admission tickets and locker vouchers for configurable events. The authenticated **Evenementen** workspace manages the catalogue; `/tickets/{slug}/` serves the standalone shop. **Evenementenkassa** handles door sales, **Rondo Scanner** handles admission and locker issue, and **Mijn kaarten** shows online purchases made with the current account.

## Configuration and inventory

`Rondo\Tickets\EventCatalog` stores private `rondo_ticket_event` posts. Each event has a stable slug, location, contact email, Mollie account, sales start, optional Early Bird deadline, order limit, payment reservation duration and one or more sessions. Session codes identify dates, opening/end times, online closing times, prices, capacity, reserved door/guest places, locker stock and assigned staff. Wall-clock inputs use `Europe/Amsterdam`; monetary values use integer euro cents.

Drafts allow incomplete configuration. Publication requires valid sales timing, location, contact, an active Mollie account and complete session capacity/pricing. `/tickets/{slug}/voorbeeld/` requires event-management permission and disables payment. Updates must supply the current `revision`; stale updates and checkout price/revision mismatches return HTTP 409. Capacity cannot be reduced below existing commitments.

Event managers edit **Voorwaarden bij het bestellen** per event through the `terms` textarea. Checkout displays this plain text below the buyer details; HTML is stripped from saved values and line breaks are retained in storage. Empty text uses `EventCatalog::DEFAULT_TERMS`; omitting the field on an update preserves the existing text. The manager catalogue response includes `default_terms` for the editor. This wording does not change refund rules: session cancellation still refunds that session's amount, including lockers.

Online capacity subtracts guest places and the larger of the door reservation or actual door usage. Door sales can use remaining non-guest capacity; free tickets consume their separate guest allocation. Reserved orders occupy stock until payment reconciliation safely releases it. Inventory changes share a filesystem lock, so production workers must share the same temporary filesystem.

Optional features include:

- Combitickets for exactly two sessions, with a positive price allocation for each. They consume one place and produce a separate ticket per session.
- A lower member price when the logged-in account links to an active, published Bondslid or Verenigingslid. Sponsor entitlement alone does not qualify. `members_only` applies the same check to the shop and checkout.
- Percentage coupons with unique codes, inclusive minute deadlines and a maximum number of reserved/paid orders. Discounts apply to admission, including combo allocations, rather than lockers.
- Lockers as online add-ons, limited by both stock and admission quantity for that session.

## Orders, payment and delivery

Private `rondo_ticket_order` posts are children of the event. They snapshot buyer details, account, channel (`online`, `door`, `guest`), method, expiry and immutable lines. Expanded line ordinals identify every individual ticket. States are `reserved`, `paid`, `expired` and `review`.

`TicketPayment` creates one non-reusable Mollie payment link on the order's snapshotted account. The public callback only triggers a provider read; settlement verifies link identity, EUR currency and the exact amount. Paid orders recover or create one paid `rondo_invoice` with `invoice_type: ticket` and a `YYYYK…` number. Free tickets have no invoice. Mail failure is tracked separately and does not undo payment.

Expiry archives the Mollie link through its update request, preserving the required description. Stock stays reserved while a bank payment is unresolved or the provider cannot be checked. A payment received after local expiry enters `review` without issuing tickets. Scheduled checks retry with backoff; exhausted unresolved reservations appear as `check_needed` in management.

`TicketDelivery` emails a bearer-protected order page and provides separate shareable item links, QR codes and private PDF downloads. Apple and Google Wallet reuse the existing configured wallet generators and the same one-use ticket code. Wallet, PDF and screenshots do not create extra entitlements. Share individual tickets; the order link grants access to the whole purchase. Correcting an email through resend rotates all old delivery links/codes. `GET /rondo/v1/my-tickets` only returns online orders purchased while signed in as the current account; matching an email address does not claim a guest purchase.

## Door sales, access and refunds

`evenementenbeheer` grants event management and free-ticket issuance. `evenementenkassa` grants the till, additionally scoped to the session's `desk_staff`. Scanner operators need `toegangscontrole` and the session's `entry_staff` or `locker_staff` assignment. Administrators bypass assignments; restricted Entree accounts cannot manage events, operate tills or refund payments. Events must be published and sessions uncancelled; till sales and ticket consumption additionally require the session's `scan_from`/`scan_until` window.

The till offers only enabled `pin`, `cash` and `ideal` methods. The initiating cashier confirms the exact amount for pin/cash; iDEAL requires Mollie verification. After payment, direct admission consumes the order's entrance tickets together; locker vouchers remain separate. Reports include sales and amounts by cashier/method, admissions, sold/issued/waiting lockers, gross revenue and confirmed/outstanding refunds.

Ticket scans are scoped to event, session and `entry` or `locker`. Only paid, current, unrevoked items can be consumed. The first accepted scan returns `valid`; a new attempt on a used item returns `used`. Retrying the same operator/request returns `recovered` and must never grant a second admission or key. See the [scanner recovery contract](#rest-contract).

Financial write permission is required to revoke paid items, cancel a session or process refunds; financial read permission alone is insufficient. Event managers can revoke free tickets. Individual reversals require unused items, their exact amount and a reason. Session cancellation closes access and records all affected positions, including locker vouchers and payments settled afterwards. A combo refund uses the cancelled session's net allocation. Revocation is immediate even while reimbursement remains unresolved. Mollie refunds reconcile the original reference after a lost response; cash/pin refunds require explicit financial confirmation.

## Retention and operations

Daily `rondo_ticket_cleanup` deletes expired unpaid orders after seven days from payment expiry. Paid-order scan records become aggregate event counts after 30 days from the last session end/scan window; buyer data and delivery secrets are removed after 90 days. `retention_hold` or any unconfirmed reversal prevents cleanup. Financial invoices remain independent of ticket contact-data cleanup.

`rondo_ticket_reconcile`, `rondo_check_ticket_order` and `rondo_ticket_refund` handle asynchronous payment, mail and reimbursement recovery. Management can recheck payment, resend delivery, inspect reversals and apply a retention hold.

Delivery records `_ticket_mail_claimed` when mail enters `sending`. A claim younger than ten minutes prevents concurrent delivery; older claims can be retried by payment checks and scheduled recovery. A stopped mail request therefore does not leave a paid order permanently stuck in `sending`.

## REST contract

All paths below are under `/rondo/v1`. Authenticated app calls use the WordPress session and REST nonce.

| Method | Path | Purpose and permission |
| --- | --- | --- |
| GET / POST | `/ticket-events` | Read catalogue (manager or financial writer); save event (manager) |
| GET | `/ticket-events/{event}/orders` | Orders and summary; manager or financial writer |
| POST | `/ticket-events/{event}/guests` | Issue free tickets; manager |
| POST | `/ticket-events/{event}/cancel` | Cancel session with `session`, `reason`; financial writer |
| POST | `/ticket-orders/{order}/revoke` | Revoke `numbers` at exact `amount`, with `reason`; paid/free permissions above |
| POST | `/ticket-orders/{order}/refund` | Reconcile reversal `key`; `confirmed: true` confirms manual reimbursement |
| POST | `/ticket-orders/{order}/resend` | Resend to `email`; manager |
| POST | `/ticket-orders/{order}/check` | Recheck Mollie; manager |
| POST | `/ticket-orders/{order}/hold` | Set boolean `hold`; manager |
| GET | `/ticket-desk` | Assigned till sessions |
| POST | `/ticket-desk/{event}` | Sell with `session`, `entry`, `locker`, `method`, `total`, `revision`, UUID-v4 `request` and optional `email` |
| POST | `/ticket-desk/order/{order}` | Initiating cashier's status, check, confirm, abort or admit action |
| GET | `/ticket-stations` | Assigned entrance/locker stations |
| GET | `/ticket-stations/counts` | Active assigned `event`, `session`, `point`; aggregate counts only |
| POST | `/ticket-stations/scan` | Consume `code` with integer `event`, `session`, `point`, UUID-v4 `request` |
| POST | `/ticket-stations/recover` | Read prior result with integer `event`, integer `order`, `session`, `point`, UUID-v4 `request` |
| GET | `/my-tickets` | Current account's online purchases |
| POST | `/ticket-events/{event}/discount` | Public coupon validation with shop nonce |
| POST | `/ticket-events/{event}/checkout` | Public checkout with shop nonce, buyer/email, items, optional combo/coupon, total, revision and 32-hex request key |
| POST | `/ticket-orders/{order}/payment` | Public provider callback; matching stored link ID required |

Checkout and coupon validation share a transient budget of 15 attempts per IP/event per minute. Invalid/stale shop nonces return 403; exhausted budget returns 429.

Recovery reads an earlier decision without resubmitting a ticket or creating a use. It only returns `recovered` for the same operator, event, session, point, order and request. Other/missing receipts return `unknown` with no item list or buyer details; the operator must withhold access/key and scan the same ticket again. The browser stores only order/request in tab-scoped session storage keyed by operator and station, never the bearer QR. If storage is blocked, recovery remains available in memory until reload. Entrance counts return `admitted`; locker counts return `locker`, `issued`, `waiting`. The scanner polls these counts every five seconds independently of individual decisions.

## Source and regression coverage

Implementation is in `includes/class-event-catalog.php`, `class-ticket-*.php`, `class-rest-ticket-events.php` and `includes/config/ticket-fields.php`. `TicketSalesTest` covers pricing, inventory, provider settlement/expiry, delivery, coupon/member eligibility, Wallet identity, station isolation, recovery, cancellation, refunds and retention. `EntreeAccountTest`, `scanner.test.mjs` and `ticketAttempt.test.mjs` cover restricted accounts, continuous input and receipt isolation.
