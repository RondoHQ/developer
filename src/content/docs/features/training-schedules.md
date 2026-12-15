---
title: "Training schedules"
---

The **Voetbal → Trainingsschema** page shows training blocks by calendar week
and provides a separate **Vast weekschema** editor for recurring training. Training managers can create
several independent, named versions per season, such as **Regulier** and **Slecht weer**, and copy
an existing version as a starting point. Exactly one saved version can be active for team pages.
Coaches can cancel their team’s training for one date without changing the recurring
schedule. Rondo makes no automatic weather decisions.

## Access

Training no longer has a feature toggle. The dedicated `manage_training` capability controls
schedule creation, editing, copying, activation, deletion, and training settings. Administrators
receive this capability automatically and retain access through `manage_options`. Other roles can
receive **Trainingsschema beheren** through **Instellingen → Beheer → Capabilities**.

The **Voetbal → Trainingsschema** navigation item is available to kader users, training managers,
match-affairs users (`can_access_wedstrijdzaken`), canteen managers (`can_approve_iva`) and team
staff (`is_team_staff`). The current-user response derives `is_team_staff` from a Mijn team entry
with `can_view_contacts: true`; having a team as a player or parent alone is insufficient.
Training managers can open `/settings/training` directly.
The capability itself does not grant general kader access or bypass person age-group restrictions.
Team and Mijn team pages show training times without a feature toggle.

**All saved versions are publicly readable through the training API.** Public reads require no
login or REST nonce. No player or parent contact data is exposed. Previously stored `training`
flag values are ignored and no longer appear in the toggle settings.

## Settings

**Instellingen → Training** contains:

- Named pitches. Each has a stable identifier and four quarters, A–D. Half pitches are AB or CD;
  three-quarter pitches are ABC or BCD; a full pitch occupies ABCD. Each quarter can also be split
  into two eighths, A1/A2 through D1/D2. Pitch names can change without breaking existing blocks.
- Named age-group defaults for duration and pitch size, plus a configurable color.
- Explicit age-group assignments per team, with optional duration and size overrides. Empty
  overrides inherit the age-group default. Without a configured default, new blocks use 60 minutes
  and a quarter pitch; the training manager can change these values before saving.

The first team selected in a new block supplies its defaults. Shared blocks have one duration and
one pitch allocation, which the administrator can adjust for the participating teams. Changing
settings never resizes or moves existing blocks. Colors update existing blocks in all versions immediately, with automatic black or white text for
readability in both themes. A pitch used by any saved version cannot be removed.

## Planning

Use the drag handle to move a block between pitches, pitch parts, and times. The grid snaps to
15-minute intervals. Choose **Hele week** for all days, or select a single day. Clicking a block opens
an accessible form for changing its day, time, duration, pitch, and participating teams; the form
also supports touch and keyboard use. A standalone block requires a label, such as keeper training. The block can select a color group;
otherwise its color follows the first linked team with an assigned age group.

The editor marks overlapping blocks and disables saving until the conflicts are resolved. The server
independently rejects concurrent use of the same pitch part or team within the same version. Adjacent
slots and independent versions may use the same resources. Multiple teams may explicitly share one block.

Saving an existing version preserves team links on the same block when a team has since been
archived (`draft`). Those links do not block unrelated changes. New links to inactive teams,
including links on new blocks, are rejected; missing or trashed teams remain invalid.

Save errors appear in the sticky action bar next to **Schema opslaan**, explicitly saying the
changes were not saved. The local draft remains available for correction and retry. Overlap
warnings also appear beside the disabled save button.

Changes remain local until **Schema opslaan**. Copying, activating, and deleting require a saved version.
Only an inactive version can be moved to WordPress trash. Identifiers remain unchanged when a version
is renamed. Editing an active version updates the training times presented to teams when saved.

## Weekly list

At `/trainingsschema`, **Veldbezetting** shows the field board and **Alle trainingen** shows a
read-only list for the selected calendar week. **Vast weekschema** opens the recurring schedule.
The list groups blocks by day and start time, showing time range, pitch and pitch part, optional
block label, and each team's **Gaat door** or **Afgemeld** status. Week navigation, a date picker,
**Deze week**, and the day selector apply to both dated views.

**Alleen trainingen met afmeldingen** includes blocks with at least one cancelled team. Shared
blocks retain all their teams, so a partial cancellation still shows which teams will train.
The list contains no cancellation or editing controls. Match-affairs and canteen access grants
viewing only; attendance changes still require the existing team-staff or training-manager policy.

## Team pages and API

**Team** and **Mijn team** show the selected week’s blocks for their team in the
active version, including dates, times, pitch parts and cancellation state.
Both use the shared `TrainingWeek` component and poll every 30 seconds while open.
The week view defaults to the current week in the WordPress timezone and supports
previous/next week, a date picker and **Deze week**. The general field board marks
fully cancelled blocks gray and shared blocks as partly cancelled.

Before a training starts, its current trainer/coach or leader can select
**Training afmelden** or **Afmelding intrekken** for their own team.
Training managers can do this for every team; Entree users cannot change attendance.
Cancellation applies only to one active schedule, block, date and team. Other teams
in a shared block and other weeks remain unchanged. The role dashboard and volunteer
planner respect that team’s dated cancellation. A cancellation does not reassign
pitch space or change recurring schedule conflicts.

On **Mijn team**, the component uses the roster card style: rounded corners, a subtle border,
matching padding, and a plain heading, without a gradient stripe or shadow. The **Team** detail
page keeps its existing card style.

See [Training API](../../api/training-schedules/) for the endpoints and payloads.

## Storage and concurrency

- `rondo_training`: private, non-public CPT without the generic WordPress REST endpoint.
- Post title: version name. The immutable numeric post ID is the version identifier.
- Native registry fields: `season`, `revision`, and the `blocks` and `cancellations` repeaters.
- Cancellation audit children: `date`, `block_id`, `team_id`, `cancelled`, `revision`, `changed_by`, `changed_at`.
- Repeater children: `block_id`, `label`, `age_group_id`, `team_ids`, `pitch_id`, `day`, `start`, `duration`, `size`, `offset`.
- `rondo_training_settings`: site-wide pitch, age-group, team-override configuration and its revision.
- `rondo_training_active`: active version ID, initially zero.

Writes use WordPress APIs and `Rondo\Fields\Fields`. Repeaters use the native count and numbered
metadata layout, including stale-row cleanup. One Options API lock serializes management requests;
revision checks reject stale saves, activations, settings updates, and deletes with HTTP 409.

Key files: `includes/class-training-schedules.php`, `includes/class-rest-training.php`,
`src/pages/Training/`, `src/hooks/useTraining.js`, and `src/components/TeamTraining.jsx`.
