---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ship-page-billing-api-openapi.yml
  format: yaml
  label: ship-page Billing API
  slug: ship-page-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-billing-api-openapi.yml
- filename: ship-page-config-api-openapi.yml
  format: yaml
  label: ship-page Config API
  slug: ship-page-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-config-api-openapi.yml
- filename: ship-page-deploy-api-openapi.yml
  format: yaml
  label: ship-page Deploy API
  slug: ship-page-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-deploy-api-openapi.yml
- filename: ship-page-domains-api-openapi.yml
  format: yaml
  label: ship-page Domains API
  slug: ship-page-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-domains-api-openapi.yml
- filename: ship-page-drops-api-openapi.yml
  format: yaml
  label: ship-page Drops API
  slug: ship-page-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-drops-api-openapi.yml
- filename: ship-page-keys-api-openapi.yml
  format: yaml
  label: ship-page Keys API
  slug: ship-page-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-keys-api-openapi.yml
- filename: ship-page-links-api-openapi.yml
  format: yaml
  label: ship-page Links API
  slug: ship-page-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-links-api-openapi.yml
- filename: ship-page-mcp-api-openapi.yml
  format: yaml
  label: ship-page MCP API
  slug: ship-page-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-mcp-api-openapi.yml
- filename: ship-page-ship-api-openapi.yml
  format: yaml
  label: ship-page Ship API
  slug: ship-page-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ship-page/openapi/ship-page-ship-api-openapi.yml
auth_types: []
description: Authentication schemes as published on ship.page
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ship-page Authentication
name_suffix: Authentication
oauth_flows: []
overview: ship-page declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ship-page
provider_slug: ship-page
scheme_count: 1
schemes:
- evidence: 'Everything is a Bearer header: Authorization: Bearer <credential> .'
  header: Authorization
  how_to_obtain: API keys (sp_…) are minted from a signed‑in dashboard session or via POST /keys with a Firebase ID token; Firebase ID tokens are obtained through Firebase Authentication (Google login or a one‑time sign‑in link by email).
  location: header
  name: Bearer
  type: http-bearer
slug: ship-page-authentication
source_filename: ship-page-authentication.yml
source_heading: Authentication Profile
source_url: https://ship.page/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ship.page/docs/authentication\nsources:\n- https://ship.page/docs/authentication\n- https://ship.page/docs/api-keys\n- https://ship.page/docs/quickstart\ndescription: Authentication schemes as published on ship.page\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Everything is a Bearer header: Authorization: Bearer <credential> .'\n  location: header\n  header: Authorization\n  how_to_obtain: API keys (sp_…) are minted from a signed‑in dashboard session or via POST /keys with a Firebase ID token; Firebase ID tokens\n    are obtained through Firebase Authentication (Google login or a one‑time sign‑in link by email).\ndocs: https://ship.page/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/ship-page/authentication/ship-page-authentication.yml
summary_line: 1 scheme
tags:
- Static Hosting
- HTML Hosting
- API Deploy
- Pro Plan
---
