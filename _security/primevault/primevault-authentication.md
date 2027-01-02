---
anonymous_access: false
api_key_in: []
api_specs:
- filename: primevault-openapi-generated.yml
  format: yaml
  label: PrimeVault External API
  slug: primevault-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primevault/openapi/_ae-authored/primevault-openapi-generated.yml
auth_types: []
description: PrimeVault authenticates API requests with an API‑user key and a short‑lived ES256 bearer token bound to the request path and body.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PrimeVault Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrimeVault declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PrimeVault
provider_slug: primevault
scheme_count: 1
schemes:
- evidence: Send the resulting bearer token with the same API‑user key in the `Api-Key` header.
  header: Authorization
  how_to_obtain: Generate a short‑lived ES256 JWT bound to the request path and body using the private key (via SDK or provided helper code).
  location: header
  name: Bearer
  type: http-bearer
slug: primevault-authentication
source_filename: primevault-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.primevault.com/api-basics/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.primevault.com/api-basics/authentication.md\nsources:\n- https://docs.primevault.com/api-basics/authentication.md\n- https://docs.primevault.com/api-user-setup/setting-up-api-user.md\n- https://docs.primevault.com/api-user-setup/api-user-testing.md\n- https://docs.primevault.com/api-user-setup/api-user-production.md\ndescription: PrimeVault authenticates API requests with an API‑user key and a short‑lived ES256 bearer token bound to the request path and body.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send the resulting bearer token with the same API‑user key in the `Api-Key` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a short‑lived ES256 JWT bound to the request path and body using the private key (via SDK or provided helper code).\nnote: No OAuth2 flows are described; authentication is performed via the two headers\
  \ above. 1 extracted row(s) were dropped because their quote\n  was not on the page.\ndocs: https://docs.primevault.com/api-basics/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/primevault/authentication/primevault-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Payments
- Stablecoins
- Cross-Border Payments
- Digital Asset Custody
- Treasury
- Cryptocurrency
- Fintech
---
