---
title: "Sponsor Companies"
---

Rondo stores sponsors as private `rondo_sponsor` posts. A company is separate
from the people who act as its contacts. All fields use the native field
registry and WordPress post meta; there are no custom tables.

## Data model

A sponsor company has a title, `publish` or `draft` status, featured-image logo,
structured address, `sponsor_role` (`businessclub` or `awc_sponsor`) and optional
stable `sponsit_contact_id`. `club_tv_priority` controls the AWC-defined display
frequency. The independent `club_tv_opt_out` flag records a Businessclub
sponsor's own preference without overwriting that frequency.

The `contacts` repeater contains `person_id`, `contact_role`, `is_primary`,
`receives_pass`, `is_primary_pass` and the stable `sponsit_person_id`. The
relation is stored only on the company. `Rondo\Sponsors\Relations` builds the
reverse person view, resolves pass eligibility and enforces one primary contact
per company and one primary sponsor-pass relationship per person.

Merging people transfers their company-owned contacts to the surviving profile,
including contacts at archived companies. Roles, Sponsit IDs and pass settings
are preserved. Matching rows at the same company are combined; conflicting
source IDs, roles or primary-pass choices must be resolved before merging.

Successful sponsor-contact logins, self-service logo replacements and actual
changes to the Club TV opt-out are stored as private `rondo_sponsor_log` posts.
Each entry keeps the sponsor, event type, timestamp and an actor-name snapshot.
Sponsor profiles return the newest 50 entries; a daily cleanup removes entries
older than 24 months. Re-saving an unchanged Club TV preference is not logged.

## Permissions and UI

Administrators and users with `sponsorbeheer` manage `/sponsors`. They can link
an existing person, create and link a new external contact, change relation
properties and archive a company. Unlinking never deletes the person. A sponsor
manager may update an external contact linked to a sponsor, but cannot change a
member/parent or delete any shared person record.

The private CPT is not exposed through `wp/v2`. Its API is:

| Method and route | Purpose |
|---|---|
| `GET`, `POST /rondo/v1/sponsors` | Search/list or create companies |
| `GET`, `PATCH`, `DELETE /rondo/v1/sponsors/{id}` | Read, update or archive |
| `POST /rondo/v1/sponsors/{id}/contacts` | Create an external person and relation |
| `POST`, `PATCH /rondo/v1/sponsors/{id}/narrowcasting-preference` | Store a Businessclub sponsor's own opt-out |
| `POST /rondo/v1/sponsors/{id}/logo/upload` | Replace the sponsor's own logo |
| `GET /rondo/v1/sponsor-person-options` | Find an existing person to link |

Person responses expose `sponsor_relationships` and `is_sponsor_contact` only
to sponsor managers. Public Club TV responses expose only company name and logo.

## Passes

A sponsor pass belongs to the person but derives its variant and displayed
company name from an active, pass-enabled relationship. If one relationship is
eligible it is selected automatically. With multiple eligible companies,
exactly one must have `is_primary_pass=true`; otherwise no arbitrary pass is
issued. Legacy person fields remain a temporary fallback during migration.

## Sponsit source transport

Sponsit contact reads and logo imports default to `SponsitApi`, with a
Playwright fallback in automatic mode. See [HTTP clients](/sync/direct-http-clients/)
for credentials, cookie-cache lifetime, Inertia reads and image validation.

## Names during synchronization

Sportlink separates first name, Dutch infix and surname; Sponsit can include
that infix in the surname. The sync compares the first name and complete
surname, together with the email address when stable source IDs are unavailable.
Multiple matches remain quarantined. Equivalent names retain their existing
Rondo layout, preventing both duplicate contacts and repeated name rewrites.
When a Sponsit-owned contact really changes its name, its obsolete separate
infix is cleared. Member identity fields remain owned by Sportlink.

Manual Businessclub contacts and Sponsit contacts use the same name comparison
for the sponsor Laposta list. That list receives the complete surname in
`achternaam`, including any separate infix.

When a Sponsit primary contact changes to a person not yet in Rondo, Sync creates that person through the sponsor contact endpoint without forcing `is_primary` on append. It then replaces the complete contacts list in one PATCH to switch the primary and retain or remove the former relation according to source data. Pending new people keep a company in the update plan even if its preview payload otherwise matches; a successful rerun converges without duplicate contacts.

## Migration

`wp rondo sponsors migrate` is a read-only dry-run. It groups legacy sponsor
persons by Sponsit company ID and then by normalized company name. Missing names,
conflicting roles and company-like pseudo-persons are review rows and are not
written.

`--overrides=<json>` accepts reviewed `company_names`, `sponsor_roles`,
`company_only_person_ids` and `skip_person_ids`. `--apply` creates or updates
only ready groups. The command is idempotent and retains legacy person IDs for
audit and rollback; it does not delete or clear the original records.

Rondo Sync subsequently owns companies with a `sponsit_contact_id`. It archives
only missing Sponsit-owned companies and never overwrites or archives manually
created companies without that ID. After archiving the final active sponsor
relationship for a person, Sync also clears the legacy `is_sponsor` and
`sponsor_pass_variant` person fields. The person record itself remains available
as a normal contact. When another active sponsor relationship remains, the
legacy sponsor fields are preserved.

## Manually managed Businessclub memberships

Businessclub memberships that do not exist in Sponsit can be grouped under one
active, manually created sponsor without a `sponsit_contact_id`. Set its role to
`businessclub` and link each Rondo person as a contact. A descriptive contact
role such as `Lid van verdienste` can explain why the person receives the
membership.

These contacts count as Businessclub members throughout Rondo. When the contact
has `receives_pass=true` and `is_primary_pass=true`, the manual Businessclub pass
remains primary even if Sponsit also links that person to another sponsor. The
Sponsit sync clears its own primary-pass flag in that case instead of replacing
the manual choice.

When merged Sponsit contacts have different email addresses, Sync groups their
pass choices by the resolved Rondo person ID. It preserves the existing primary
relation while that relation remains eligible for a pass, so a later sync cannot
move the primary pass back to another sponsor merely because source order changes.

The Sponsit-to-Laposta step also includes active contacts from manual
Businessclub sponsors. A manual Businessclub relation takes precedence over an
AWC Sponsor relation for the `businessclub`, `bedrijfsnaam` and
`sponsorvariant` fields. Existing Sponsit source IDs are retained when the same
person also has a Sponsit-backed relation.

## Configured club labels

The sponsor-role selectors, filters, person-relation cards and validation messages show `Sponsor {club name}` and `Businessclub {club name}` from Clubnaam. The native field registry exposes the same choices. Persist and filter using `awc_sponsor` and `businessclub`; those machine values remain stable when the club name changes. Sponsor Wallet titles also use Clubnaam rather than the Wallet issuer name.
