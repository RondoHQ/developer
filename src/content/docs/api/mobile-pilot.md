---
title: Native mobile pilot retired
---

The opt-in AWC and demo native pilots were retired in Rondo Club 35.194.2.
The shared gateway, plugin packages, native build tooling and tests were removed
with `mobile/`. The `rondo-mobile-pilot/v1` adapter used by both pilot sites and the
`rondo-mobile-spike/v1` adapter are no longer supplied by the repository.
Do not use the former authorization, token, refresh, read, Wallet or revocation
instructions as an active API contract.

The nginx configuration returns HTTP 410 for `/rondo-app/callback` and HTTP 404
for `/.well-known/apple-app-site-association`. Theme deployments exclude retired
mobile files from archives and inherited release content. Independently installed
standalone plugins are outside that theme archive; their state must be checked
separately when retiring an existing installation.

Use the [web app/PWA](/features/app-access/) and existing
[membership-pass Wallet routes](/api/membership-passes/) instead. Existing
WordPress browser authentication and the [FreeScout OIDC integration](/integrations/freescout-oidc/)
remain separate systems. See [retired experiment](/architecture/mobile-spike/).
