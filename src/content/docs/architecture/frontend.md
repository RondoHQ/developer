---
title: "Frontend Architecture"
---


This document describes the React Single Page Application (SPA) that powers the Rondo Club frontend.

## Error reporting

The React root reports caught and uncaught errors through the Sentry-compatible GlitchTip SDK. Startup exceptions and Axios responses with status 500 or higher use the same reporter. WordPress provides the frontend DSN, environment, same-origin diagnostics tunnel and performance toggle through `rondoConfig.errorMonitoring`. React Router tracing samples 10% of page loads/navigation and propagates traces only to the site's `/wp-json/` requests. Separate error and transaction filters remove request data and member context. See [Error monitoring with GlitchTip](/architecture/error-monitoring/) for sampling controls, transport limits and private source-map uploads required by production builds.

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19 | UI library |
| React Router | 7 | Client-side routing via `react-router-dom` |
| TanStack Query | Latest | Server state management and caching |
| Axios | Latest | HTTP client |
| Tailwind CSS | 4 | Styling |
| Vite | 8 | Build tool and dev server |

## Directory Structure

```
src/
├── api/
│   └── client.js         # Axios instance and API helpers
├── components/
│   ├── import/           # Import wizard components
│   └── layout/           # Layout wrapper component
├── constants/
│   └── app.js            # Application-wide constants
├── hooks/                # Custom React hooks
├── pages/                # Route page components
│   ├── Commissies/       # Committee list and detail
│   ├── Contributie/      # Fee overview, member list, not-yet-invoiced
│   ├── DisciplineCases/  # Discipline cases list
│   ├── Feedback/         # Feedback list and detail
│   ├── Finance/          # Invoice list, invoice detail, finance settings
│   ├── People/           # People list and detail
│   ├── Settings/         # App settings, relationship types, custom fields
│   ├── Teams/            # Team list and detail
│   ├── Todos/            # Todo list
│   └── VOG/              # VOG certificate tracking
├── utils/                # Utility functions
├── App.jsx               # Main routing component
├── main.jsx              # Application entry point
└── index.css             # Global styles (Tailwind imports)
```

## Global Styling Conventions

Shared visual styles are defined in `src/index.css` to keep page components consistent.

- **Heading typography**
  - `h1` and `h2` default to Montserrat with a stronger title weight.
  - Brand gradient heading treatment is applied through `h1.text-brand-gradient`, `h2.text-brand-gradient`, or `.brand-heading`.
  - Use `.heading-plain` to explicitly opt out of gradient text on detail/legal contexts.
  - Section `h3` headings use light `#dce4ff` under `.dark`, keeping the shared blue headings readable on dark surfaces.
- **Cards**
  - Use the shared `.card` class for standard content containers.
  - `.card` includes the light neutral surface, subtle border/shadow, and a 3px brand gradient top accent.
  - Hover states are defined centrally so card interactions remain consistent across pages.
- **Wide data tables**
  - The people list uses `FloatingHorizontalScrollbar` to mirror its native horizontal scroll position while the bottom of the table is outside the viewport.
  - The floating scrollbar observes both the table size and the nested desktop `<main>` scroll container, and automatically disappears when the native scrollbar becomes visible.
  - Horizontal table containers use `data-horizontal-scroll="true"` for shared momentum scrolling and pull-to-refresh coordination.
  - Do not restrict these containers to `touch-action: pan-x`: mobile pages use document-level vertical scrolling, so a vertical gesture that starts on a table must remain available to the page.
- **Person name columns**
  - Person lists use separate `first_name` and `last_name` columns; do not introduce a combined `name` or `person_name` data column.
  - Render the surname with `formatPersonSurname(infix, last_name)`, but sort it with `comparePersonNames(..., 'last_name')` so Dutch infixes do not determine the alphabetical position.
  - Keep `name` only for compact display contexts and backwards-compatible API fallbacks, such as search results, cards, and selectors.
  - CSV exports from person lists use separate `Voornaam` and `Achternaam` columns. The displayed surname includes the infix.

## Entry Points

### `src/main.jsx`

Application bootstrap:
- Creates React root with StrictMode
- Configures TanStack Query client
- Wraps app in BrowserRouter and QueryClientProvider

```jsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      retry: 1,
    },
  },
});
```

### `src/App.jsx`

Main routing component:
- Defines all application routes
- Implements `ProtectedRoute` wrapper for authentication
- Wraps protected routes in `Layout` component

### `src/components/layout/Layout.jsx`

Application shell behavior:
- Uses document-level scrolling on mobile and a fixed viewport-height shell with a scrollable `<main>` region on desktop.
- Uses dynamic viewport units (`dvh`) and subtracts a CSS admin-bar offset variable (`--rondo-admin-bar-offset`) so mobile pages can scroll to the real end even when the WordPress admin bar is visible.
- Applies `min-h-0` on nested flex containers to prevent content clipping in long detail pages.
- Applies extra mobile bottom padding on `<main>` (including `env(safe-area-inset-bottom)`) so pages with long content remain reachable above mobile browser chrome and fixed bottom UI elements.
- Keeps member-facing links in a separate **Persoonlijk** group above the capability-filtered club navigation. The profile route is exposed through the linked name/avatar in the account area instead of as a duplicate navigation item.

The personal **Mijn commissies** link opens `/mijn-commissies` only when `has_my_committees` is true. Its `CapabilityRoute` uses the same flag. `MyCommittees` loads `/rondo/v1/my-committees` through `prmApi.getMyCommittees()` and shares `RosterMemberCard` with Mijn team; committee cards suppress parents and expand contacts only when `can_view_contacts === true`. The roster query rechecks every 60 seconds and on mount, focus and reconnect, with no retained cache or automatic retry. The service worker uses NetworkOnly for this endpoint. See [My Committees](/features/my-committees/) for the complete data and access contract.

Club navigation places **Commissies** after the Relaties section and before Sponsoren. **Voetbal** follows Sponsoren and groups Teams, Kaderlijst, Trainingsschema, Toernooien, Toegangsstatistieken and Tuchtzaken. Its `/voetbal` landing page shows responsive link tiles for the accessible child pages. `src/utils/footballNavigation.js` defines the shared order, labels, icons, URLs and capabilities for both tiles and sidebar. `canAccessFootball()` derives the section and route access check from those same items; each child retains its existing capability requirements and URL. **Jubilarissen** is the first child of Vrijwilligers and keeps its kader access.

**Communicatie** follows Financiën and groups Enquêtes (`/communicatie/enquetes`), Planning (`/communicatie/planning`), Club TV (`/narrowcasting`) and App access (`/app-toegang`). Its `/communicatie` overview displays accessible child links using the shared definitions in `src/utils/communicationNavigation.js`. Overview access requires at least one accessible child; each child retains its capability and feature-toggle checks. The survey list/detail routes accept either `can_access_enquetes` or `can_access_enquete_resultaten`; management and result tabs use their separate rights. See [surveys](/features/surveys/#permissions).

Sections are grouped before capability filtering. When a parent is hidden, accessible children appear as standalone links instead of joining the preceding section. Desktop and mobile use the same navigation structure, including persisted collapse state. Sections can be collapsed even while their parent or a child is selected; navigation and reloads respect that choice.

## Route and account loading

`src/lazyPages.js` shares page-module loads between navigation intent and rendering. The signed-in initial route starts loading before the React root mounts. Sidebar hover, focus and touch start prepare supported page modules and permission-appropriate queries from `src/api/pageQueries.js`; speculative loading skips the current path and connections with Save-Data enabled. Already loaded modules render directly; failed speculative imports can be retried on navigation.

The signed-in HTML has no-cache headers and embeds `window.__rondoAccount` using the same current-user serializer as `/rondo/v1/user/me`. The API client consumes it once only when its ID matches `rondoConfig.userId`, then falls back to the normal authenticated endpoint. It replaces the former dashboard preload.

The sidebar reads `/dashboard/navigation` rather than the full dashboard. VOG and discipline counters are requested only for visible expanded links; finance badges use compact count endpoints, or reuse the finance dashboard queries while on that page. **Persoonlijk** can collapse when other club navigation is visible; when it is the only group it stays expanded. Collapse state remains in `rondo:sidebar:collapsed`.

Reference selectors use `fetchReferences()` with explicit IDs, batches of at most 100, and selected response fields. Empty/invalid IDs make no collection request. Task person options load only while the picker is open, search with a 200 ms debounce, and paginate 25 people at a time with **Meer leden laden** and retry controls. Selected people are fetched separately by ID. Mijn team starts its private roster request inside the authorized route while its page module loads.

See [Scoped read models and caches](/architecture/read-models/) for backend snapshots, roster indexing and invalidation.

### Direct person-profile startup

On a signed-in direct visit to `/people/{id}`, WordPress emits `modulepreload` links for the app entry, profile module and their static dependencies. Dynamic dialogs remain lazy; the profile task dialog and its rich text editor load when opened. Vite groups stable packages in `vendor` and app/shared profile helpers in `shell`.

For a kader account, `rondo_profile_snapshot()` uses WordPress's REST preloader with the current user's permissions. Only a successful person response with canonical `fields` allows secondary shift and finance reads. The HTML embeds these results in `window.__rondoProfile`; finance requires `can_access_financieel` and is omitted when `financeSeason` is present. The client checks the account and person IDs before seeding the normal detail, shifts, history and fee query keys, then deletes the profile global. Numeric JSON account IDs match WordPress's localized string IDs through `matchesAccount()`. Missing data, client-side navigation and selected financial seasons use the normal API; fresh seeded keys avoid duplicate requests.

Person details, shifts and permitted finance reads start in parallel on navigation. Profile person reads (`profile_references=1`), shift reads, fee reads and finance history have a four-second transport timeout, allowing the existing single query retry. The shared module-load watchdog below also covers direct profiles.

The initial profile uses compact work/relative references and a task-only timeline summary. Full timeline entries and participant references load when **Tijdlijn** opens; invoice links load on **Tuchtzaken**, and relationship types load when their editor opens. The financial card renders only with finance access. See the [People API](/api/people/#profile-references-and-timeline-summary) and [financial history](/features/financial-history/#combined-profile-read) for response contracts.

### Module-load recovery and asset reuse

Signed-in app entry loads and lazy page imports use `rondoWatchLoad()`. It waits for a quiet resource-download interval of at least six seconds, extended to twenty times the document response time with a thirty-second ceiling. Completed resource downloads restart the quiet interval. Entry readiness or unmounting stops the relevant watch; pointer, keyboard, input and page-exit events cancel it. A changed URL, hidden/offline tab or `history.state.rondoLoadRetried` prevents a reload. The history flag bounds recovery to one reload per history entry.

Browser monitoring reads its release from `rondoConfig.version`, so version changes do not rewrite otherwise identical JavaScript. Stable vendor code includes TanStack Query core and Sentry/Web Vitals. The worker precaches the app shell, selected fonts and `main`, `vendor` and `rolldown-runtime` scripts; page chunks remain runtime-cached. Hashed assets use their filenames without an extra Workbox revision, and hashed CSS has no theme-version query. Only the React shell omits WordPress block/classic/global styles; its required body/figure rules live in `src/index.css`.

### List loading and rendering

The people list waits for actual saved column preferences, including after placeholder width data. Team names load alongside the list only when the Team column and team permission are present. A full 100-team response triggers bounded lookups for missing referenced IDs; a shorter result is treated as the viewer's complete accessible set. VOG and onboarding lists request their explicit `listColumns` contracts from `personListColumns.js`, including every field used by filtering or export.

`useProgressiveRows()` initially draws 100 sorted/filtered rows, then appends at least 50 as the spacer approaches within 1,500 pixels of the viewport. Existing rows retain their DOM nodes. The spacer preserves table height; totals, exports and selection continue to use all rows. Printing, Ctrl/Cmd+F and the **Alle … rijen tonen om op de pagina te zoeken** button reveal all rows. Sort/filter changes reset the drawn subset. The shared DataTable and contribution list use this helper; DataTable selection reaches cells through `selectedIds`/`isSelected` rather than rebuilding every column definition.

Club lint uses ESLint 10 with `@eslint-react/eslint-plugin` and `eslint-plugin-react-hooks` 7. Existing findings are tracked in `eslint-suppressions.json`; prune resolved entries with `eslint --prune-suppressions`. CI still requires zero warnings.

## Routing

### Route Structure

| Path | Component | Description | Access |
|------|-----------|-------------|--------|
| `/login` | `Login` | Public login page | Public |
| `/` | `Dashboard` | Home dashboard | Auth |
| `/people` | `PeopleList` | Leden, ouders en externe contacten | Auth |
| `/people/:id` | `PersonDetail` | View contact | Auth |
| `/teams` | `TeamsList` | Team list | Auth |
| `/teams/:id` | `TeamDetail` | View team | Auth |
| `/kaderlijst` | `Kaderlijst` | Active staff roster | Kaderlijst capability or general kader account |
| `/mijn-commissies` | `MyCommittees` | Own current committee rosters | `has_my_committees` |
| `/commissies` | `CommissiesList` | Committee list | Auth |
| `/commissies/:id` | `CommissieDetail` | Committee detail | Auth |
| `/todos` | `TodosList` | Todo list | Auth |
| `/feedback` | `FeedbackList` | Feedback list | Auth |
| `/feedback/:id` | `FeedbackDetail` | Feedback detail | Auth |
| `/vog` | `VOG` | VOG certificate tracking | VOG capability |
| `/vog/:tab` | `VOG` | VOG tab view | VOG capability |
| `/tuchtzaken` | `DisciplineCasesList` | Discipline cases | Fairplay capability |
| `/financien/contributie` | `Contributie` | Fee overview | Financieel capability |
| `/financien/contributie/:tab` | `Contributie` | Fee tab view | Financieel capability |
| `/financien/betaalstatistieken` | `Betaalstatistieken` | Filterable payment statistics and income charts | Financieel capability |
| `/financien/facturen` | `Facturen` | Invoice list | Financieel capability |
| `/financien/facturen/:id` | `FactuurDetail` | Invoice detail | Financieel capability |
| `/financien/instellingen` | `FinanceSettings` | Finance configuration | Financieel capability |
| `/settings` | `Settings` | Settings page | Auth |
| `/settings/:tab` | `Settings` | Settings tab | Auth |
| `/settings/relationship-types` | `RelationshipTypes` | Manage relationship types | Auth |
| `/settings/custom-fields` | `CustomFields` | Custom field management | Auth |
| `/settings/feedback` | `FeedbackManagement` | Feedback settings | Auth |

In `PeopleList` toont de kolom **Team** uitsluitend een actuele teamkoppeling uit `work_history`. Beëindigde teamfuncties blijven beschikbaar in het persoonsdossier, maar verschijnen niet als huidig team in de lijst.

**Capability-based route guards:** Routes under `/financien/` require `financieel` capability, `/vog` requires VOG capability, `/tuchtzaken` requires fairplay capability, and `/kaderlijst` requires `can_access_kaderlijst`. These are enforced by `CapabilityRoute` wrapper components.

### Authentication

The `ProtectedRoute` component checks authentication state:
- Shows loading spinner while checking
- Redirects to `/login` if not authenticated
- Renders children if authenticated

```jsx
function ProtectedRoute({ children }) {
  const { isLoggedIn, isLoading } = useAuth();
  
  if (isLoading) return <LoadingSpinner />;
  if (!isLoggedIn) return <Navigate to="/login" replace />;
  
  return children;
}
```

## API Client

### `src/api/client.js`

Configures Axios for WordPress REST API communication.

**Configuration:**
```jsx
const api = axios.create({
  baseURL: config.apiUrl || '/wp-json',
  headers: {
    'Content-Type': 'application/json',
    'X-WP-Nonce': config.nonce || '',
  },
});
```

**Interceptors:**
- **Request:** Updates nonce from `window.rondoConfig` before each request
- **Response:** First attempts bounded nonce recovery for WordPress nonce rejection; remaining 401 responses redirect to login and 403 responses log an error.

### Stalled read recovery

The Axios adapter wraps `recoverStalledReads()`. A GET without its own timeout or cancellation signal is sent once more after ten seconds without download progress. Blob/export reads and selected slower service routes (fees, volunteer, newsletter, Lettermint, Twelve, Rabobank and narrowcasting) wait sixty seconds. Offline clients keep waiting. The duplicate adds `_retry=1` to avoid waiting on the same browser cache entry; it preserves query parameters and keeps the original request alive.

The first successful response wins and aborts the other attempt. HTTP 401/403/404 stops both immediately. Other failures allow the remaining attempt a bounded chance to succeed; no third adapter attempt is created. Writes and reads with their own timeout or signal bypass this adapter recovery. TanStack Query's existing retry policy and nonce recovery remain separate. `stalledReads.test.mjs` and `loadRecovery.test.mjs` cover these boundaries.

### REST session recovery

`installNonceRecovery()` in `src/api/nonce-recovery.js` handles HTTP 403
`rest_cookie_invalid_nonce`. Signing in again in another window changes the shared
login cookie while existing windows retain their old REST nonce.

The client fetches `window.rondoConfig.sessionRefreshUrl` with same-origin cookies
and `cache: 'no-store'`. This points to the authenticated, read-only AJAX action
`/wp-admin/admin-ajax.php?action=rondo_rest_session`, which returns
`{ success: true, data: { userId, nonce } }` with no-cache headers. It needs the
current login cookie and has no logged-out action.

Concurrent failures share one refresh. If the returned user ID matches the page's
configured user, the client updates the nonce and retries the original request
once, preserving its method and body. WordPress rejects an invalid nonce before
the endpoint runs, so this retry can include writes. A delayed rejection reuses
an already refreshed nonce. A changed account reloads the page without replaying
the request. Failed refreshes, missing nonces and repeated rejections preserve
the original error. Other permission, server and network failures do not trigger
this recovery.

`RestSessionTest.php` reproduces the changed-cookie failure. The JavaScript tests
in `tests/js/nonceRecovery.test.mjs` cover concurrency, retained write bodies,
retry limits, account changes and the AJAX fetch contract.

### API Helpers

Two exported objects wrap common API calls:

**`wpApi`** - WordPress standard endpoints:
```js
wpApi.getPeople(params)
wpApi.getPerson(id, params)
wpApi.createPerson(data)
wpApi.updatePerson(id, data)
wpApi.deletePerson(id)
// ... similar for teams, dates, taxonomies
```

**`prmApi`** - Custom PRM endpoints:
```js
prmApi.getDashboard()
prmApi.search(query)
prmApi.getReminders(daysAhead)
prmApi.getCurrentUser()
prmApi.sideloadGravatar(personId, email)
prmApi.uploadPersonPhoto(personId, file)
// ... and more
```

## WordPress Configuration

The app receives configuration from WordPress via `window.rondoConfig`:

```js
window.rondoConfig = {
  apiUrl: '/wp-json',
  nonce: 'abc123...',
  isLoggedIn: true,
  userId: 1,
  loginUrl: '/wp-login.php',
  logoutUrl: '/wp-login.php?action=logout',
  siteName: 'My CRM',
};
```

This is injected by `functions.php` during page load.

## Custom Hooks

### `useAuth` (`src/hooks/useAuth.js`)

Returns authentication state from WordPress config:
```js
const { isLoggedIn, userId, loginUrl, logoutUrl, isLoading } = useAuth();
```

### `usePeople` (`src/hooks/usePeople.js`)

People data hooks with TanStack Query:

| Hook | Purpose |
|------|---------|
| `usePeople(params)` | Fetch all people (paginated) |
| `usePerson(id)` | Fetch single person |
| `usePersonTimeline(id)` | Fetch person's timeline |
| `usePersonDates(id)` | Fetch person's dates |
| `useCreatePerson()` | Create person mutation |
| `useUpdatePerson()` | Update person mutation |
| `useDeletePerson()` | Delete person mutation |
| `useCreateNote()` | Create note mutation |
| `useDeleteNote()` | Delete note mutation |
| `useCreateActivity()` | Create activity mutation |
| `useDeleteDate()` | Delete date mutation |

**Query Key Structure:**
```js
peopleKeys = {
  all: ['people'],
  lists: () => [...all, 'list'],
  list: (filters) => [...lists(), filters],
  details: () => [...all, 'detail'],
  detail: (id) => [...details(), id],
  timeline: (id) => [...detail(id), 'timeline'],
  dates: (id) => [...detail(id), 'dates'],
};
```

### `useDashboard` (`src/hooks/useDashboard.js`)

Dashboard and utility hooks:

| Hook | Purpose |
|------|---------|
| `useDashboard()` | Fetch dashboard summary |
| `useReminders(daysAhead)` | Fetch upcoming reminders |
| `useSearch(query)` | Global search (min 2 chars) |

### `useDocumentTitle` (`src/hooks/useDocumentTitle.js`)

Document title management:

| Hook | Purpose |
|------|---------|
| `useDocumentTitle(title)` | Set specific page title |
| `useRouteTitle(customTitle)` | Auto-set title based on route |

### `useWorkspaces` (`src/hooks/useWorkspaces.js`)

Workspace and sharing hooks for multi-user collaboration:

| Hook | Purpose |
|------|---------|
| `useWorkspaces()` | Fetch all workspaces for current user |
| `useWorkspace(id)` | Fetch single workspace with members |
| `useCreateWorkspace()` | Create workspace mutation |
| `useUpdateWorkspace()` | Update workspace mutation |
| `useDeleteWorkspace()` | Delete workspace mutation |
| `useAddWorkspaceMember()` | Add member to workspace |
| `useRemoveWorkspaceMember()` | Remove member from workspace |
| `useUpdateWorkspaceMember()` | Update member role |
| `useWorkspaceInvites(workspaceId)` | Fetch pending invites |
| `useCreateWorkspaceInvite()` | Create and send invite |
| `useRevokeWorkspaceInvite()` | Revoke pending invite |
| `useValidateInvite(token)` | Validate invite token (public) |
| `useAcceptInvite()` | Accept invite and join workspace |

**Query Key Structure:**
```js
['workspaces']                          // List all workspaces
['workspaces', id]                      // Single workspace
['workspaces', workspaceId, 'invites']  // Workspace invites
['invite', token]                       // Invite validation
```

### `useSharing` (`src/hooks/useSharing.js`)

Direct sharing hooks for sharing individual posts with specific users:

| Hook | Purpose |
|------|---------|
| `useShares(postType, postId)` | Fetch users a post is shared with |
| `useAddShare()` | Share post with a user mutation |
| `useRemoveShare()` | Remove share from a user mutation |
| `useUserSearch(query)` | Search users for sharing (min 2 chars) |

**Query Key Structure:**
```js
['shares', postType, postId]  // Shares for a specific post
['users', 'search', query]    // User search results
```

**Usage Example:**
```js
const { data: shares } = useShares('people', personId);
const addShare = useAddShare();
const removeShare = useRemoveShare();
const { data: users } = useUserSearch('john');

// Add a share
await addShare.mutateAsync({
  postType: 'people',
  postId: 123,
  userId: 456,
  permission: 'view' // or 'edit'
});

// Remove a share
await removeShare.mutateAsync({
  postType: 'people',
  postId: 123,
  userId: 456
});
```

### `useVersionCheck` (`src/hooks/useVersionCheck.js`)

Version checking for PWA/mobile app cache invalidation:

```js
const { hasUpdate, currentVersion, latestVersion, currentBuildTime, latestBuildTime, checkVersion } = useVersionCheck({
  checkInterval: 15 * 60 * 1000, // Check every 15 minutes (default)
});
```

| Property | Type | Description |
|----------|------|-------------|
| `hasUpdate` | boolean | True when a fresh server response identifies a different build |
| `currentVersion` | string or null | Version loaded with the current page |
| `latestVersion` | string or null | Latest version from server (when update available) |
| `currentBuildTime` | string or null | Build timestamp embedded in this page |
| `latestBuildTime` | string or null | Different server build, or null when no update is detected |
| `checkVersion` | function | Manually trigger a version check |

**Check triggers:**
- Initial fallback check 60 seconds after mount
- Periodic check every 15 minutes (configurable)
- When the tab becomes visible and the configured interval has elapsed
- Concurrent checks are deduplicated

**Backend endpoint:** `/rondo/v1/version` returns `version` and `buildTime` with `Cache-Control: no-store, private`. The client adds a unique `_t` query parameter to bypass responses stored by older workers. `rondo_get_build_time()` reads the production manifest modification time, or returns `null` when no manifest exists.

## Utility Functions

### `src/utils/formatters.js`

| Function | Purpose |
|----------|---------|
| `decodeHtml(html)` | Decode HTML entities |
| `getTeamName(team)` | Get decoded team name |
| `getPersonName(person)` | Get decoded person name |
| `getPersonInitial(person)` | Get first initial for avatars |
| `sanitizePersonAcf(acfData, overrides)` | Sanitize ACF data for API |

## Constants

### `src/constants/app.js`

```js
export const APP_NAME = 'Rondo Club';
```

## State Management

### Rich text editor lifecycle

The shared `src/components/RichTextEditor.jsx` creates its Tiptap editor after React commits the component, using `immediatelyRender: false`. Deferred mounting, including the invoice form, can otherwise leave effects referencing an editor that Tiptap has already destroyed. The toolbar and effects that update editability or synchronize server-sanitized content check both the editor reference and `editor.isDestroyed` before using it. Content synchronization keeps `emitUpdate: false` so it does not create a second user edit.

### Server State (TanStack Query)

All server data is managed via TanStack Query:
- **Automatic caching** - 5 minute stale time by default
- **Cache invalidation** - Mutations explicitly invalidate or refresh related queries
- **Background refetching** - Data stays fresh
- **Loading/error states** - Handled consistently

The global query client disables refetching when a cached query remounts. A mutation that changes data shown on another route must therefore refresh that inactive destination query before navigation. For volunteer calendars, use `refreshShiftCalendars(queryClient)` so every cached manager, signup, and task-filter variant is refreshed.

### Client State

Minimal client state via:
- **Component state** - `useState` for form inputs, UI state
- **URL state** - Route parameters, search params
- **Zustand** - Available for complex client state (currently unused)

## Build Configuration

### Development

```bash
npm run dev
```

- Vite dev server at `http://localhost:5173`
- Hot Module Replacement (HMR) enabled
- Theme auto-detects dev server when `WP_DEBUG` is true

### Production

```bash
npm run build
```

- Output to `dist/` directory
- Generates `manifest.json` for WordPress asset loading
- CSS and JS are hashed for cache busting

### Vite Configuration

Key settings from `vite.config.js`:
- Path alias: `@` → `src/`
- Output: `dist/assets/`
- Manifest: Enabled for WordPress integration
- PWA precache: App-shell assets only; lazy route chunks use runtime `CacheFirst` caching

## Styling

### Tailwind CSS

All styling uses Tailwind utility classes. Configuration in `tailwind.config.js`.

### Global Styles

`src/index.css` includes:
- Tailwind directives (`@tailwind base/components/utilities`)
- Custom component classes
- CSS variables for theming

## PWA/Mobile App Support

### Version checks and explicit updates

`ReloadPrompt` shows the Dutch **Update beschikbaar** prompt only when a fresh server check confirms a different build. A waiting service worker triggers a version check, but cannot show the prompt by itself: it may belong to the build already loaded. The prompt asks users to save their changes and offers **Later** and **Nu herladen**. Dismissing it hides that server build until a different build appears or the document reloads; worker-state changes do not reset dismissal.

`useVersionCheck` compares `/rondo/v1/version`'s `buildTime` with the timestamp embedded in `window.rondoConfig.buildTime`, so a deployment can be detected even when the theme version stays the same. The first check waits one minute; later checks run every 15 minutes and when the tab becomes visible after a check is due. Checks without a loaded build timestamp and overlapping requests are skipped. Separately, service-worker update checks run every 15 minutes and when the document becomes visible, provided the browser is online.

A successful response matching the loaded build clears any earlier update notice. Missing server timestamps clear it too. A failed network check preserves the previous state without inventing an update. Without a loaded production manifest timestamp, checks do not run. `tests/js/appUpdate.test.mjs` covers these cases; `tests/Wpunit/PwaManifestTest.php` checks the uncached endpoint and matching shell timestamp.

Only **Nu herladen** activates a waiting worker with `SKIP_WAITING`. `reloadForUpdate()` waits for activation/redundancy or a three-second fallback, then reloads the requesting document. A missing, failed or unresponsive worker still permits the reload. Activation from another tab does not automatically reload this tab. Registrations and shared caches are retained, preserving other tabs' unsaved work. The former separate `UpdateBanner` and cache-deletion reload path have been removed.

Deployment [retains retired assets for seven days](/architecture/deployment/#frontend-asset-retention), allowing open tabs to load older lazy chunks during that grace period.

### PWA asset caching

The service worker precaches only the app shell: the main stylesheet, entry script, shared vendor/runtime chunks, offline page, icons, and fonts. Lazy page chunks are fetched on first use and then stored in the `rondo-assets` runtime cache for up to one year. Hashed filenames make long-lived caching safe.

This keeps first-install traffic predictable during a login wave. Do not broaden `globPatterns` to all JavaScript files: that would make every new user download the complete application, including rarely used finance, editor, and scanner screens.

The generated worker remains in `dist/sw.js`, but WordPress serves it publicly at `/sw.js`. The root URL lets the worker control the complete application without relying on a hosting-provider-specific `Service-Worker-Allowed` header for a static theme file. Vite's PWA base and scope must therefore stay `/`; Workbox must remain inlined, and `modifyURLPrefix` must keep precached resources under `/wp-content/themes/rondo-club/dist/`.

### Private API caching and account changes

Every `/wp-json/` request uses Workbox `NetworkOnly`. Private REST responses are no longer kept in the old `api-cache`, so they cannot cross identities during [account switching](/features/account-switching/). The switcher clears query state and legacy API cache, reloads the app with the target permissions and nonce, and signals other tabs through `rondo-account-changed`.

The dashboard hook does not seed the `current-user` query from its cached `current_user` response. Account-switcher availability and other current-user flags remain owned by the current-user query, so an older dashboard response cannot hide the switcher.

### Dashboard preload

WordPress starts the dashboard REST request from the HTML head so it can overlap with JavaScript startup. This preload only runs for an authenticated request to the site root. Direct links to another SPA route must not preload the dashboard, because the response would be discarded while still consuming PHP and database capacity.

The inline script immediately attaches a no-op rejection handler to `window.__dashboardPreload`, preventing an unhandled network rejection before React starts. Keep the original promise in that global: `prmApi.getDashboard()` consumes it once and clears the reference. If the preload rejects, returns a non-success HTTP response, or fails JSON parsing, the helper falls back to the normal Axios request to `/rondo/v1/dashboard`.

## Volunteer load testing

The repository contains a demo-only k6 journey at `tests/load/volunteer-journey.js`. It creates a real WordPress session for a unique synthetic volunteer, opens `/vrijwillig`, and calls `user/me`, `my-shifts`, and `shifts/available`. Signup mode lets multiple volunteers claim the same synthetic shift at nearly the same time.

Use `bin/load-test-fixtures.php` through `wp eval-file` to seed, reset, verify, or remove the synthetic users, people, dienst types, and shifts. The script refuses every host except `demo.rondo.club` and marks every generated record with `_rondo_load_test_fixture=1`. After a concurrent signup run, always use `verify`; successful HTTP responses alone do not prove that every read-modify-write survived.

Because demo and production share a server, run 5, 25, and 50 virtual-user steps separately. Run 100 only after production remains stable. Full commands and stop criteria are documented in `tests/load/README.md` in the theme repository.

## Deferred rich-text editor

`LazyRichTextEditor` wraps the editor in `React.lazy` and `Suspense`. Settings, invoice drafts, newsletters, tasks, meetings and timeline modals load the editor library when an editor is rendered. The fallback keeps the requested minimum height while the shared editor chunk loads.

## Related Documentation

- [REST API](./rest-api.md) - Backend API reference
- [Data Model](./data-model.md) - Post types and fields
- [Architecture](./architecture.md) - Overall system architecture
