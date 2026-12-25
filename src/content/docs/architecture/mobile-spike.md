---
title: Capacitor mobile experiment retired
---

The Capacitor experiment was retired in Rondo Club 35.194.2. The `mobile/`
package, native projects, spike/demo/pilot plugins and their tests have been
removed from the source repository. Their former setup, token and device-session
instructions no longer describe supported functionality.

Use the existing [web app and PWA](/features/app-access/) for app access and
[membership passes](/features/membership-passes/) for Apple/Google Wallet support.
These remain separate from the retired native adapters.

The deployment archive and candidate preparation exclude `mobile/`, including
when `--prune` is not used, so an older release cannot reintroduce the removed
files as host-only content. The nginx protection configuration returns HTTP 410
for `/rondo-app/callback` and HTTP 404 for the former Apple association file.
See [native pilot retirement](/api/mobile-pilot/) and
[production deployment](/architecture/deployment/).
