---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bordfeed-billing-api-openapi.yml
  format: yaml
  label: Bordfeed Billing API
  slug: bordfeed-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-billing-api-openapi.yml
- filename: bordfeed-companies-api-openapi.yml
  format: yaml
  label: Bordfeed Companies API
  slug: bordfeed-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-companies-api-openapi.yml
- filename: bordfeed-feeds-api-openapi.yml
  format: yaml
  label: Bordfeed Feeds API
  slug: bordfeed-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-feeds-api-openapi.yml
- filename: bordfeed-jobs-api-openapi.yml
  format: yaml
  label: Bordfeed Jobs API
  slug: bordfeed-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-jobs-api-openapi.yml
- filename: bordfeed-search-api-openapi.yml
  format: yaml
  label: Bordfeed Search API
  slug: bordfeed-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-search-api-openapi.yml
- filename: bordfeed-system-api-openapi.yml
  format: yaml
  label: Bordfeed System API
  slug: bordfeed-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-system-api-openapi.yml
- filename: bordfeed-templates-api-openapi.yml
  format: yaml
  label: Bordfeed Templates API
  slug: bordfeed-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-templates-api-openapi.yml
auth_types: []
description: Authentication methods for Bordfeed API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Bordfeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bordfeed declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Bordfeed
provider_slug: bordfeed
scheme_count: 3
schemes:
- evidence: Sign in with OAuth 2.1 and PKCE.
  flows:
  - authorization_code
  how_to_obtain: Use a client ID metadata document or dynamic client registration; the human signs in with Google or an emailed link and picks an organization.
  name: OAuth 2.1 PKCE
  type: oauth2
- evidence: 'Send the key as `Authorization: Bearer <key>` or `x-api-key: <key>`.'
  header: Authorization
  how_to_obtain: Create a key in the dashboard under API Keys or via the self‑serve email‑code sign‑up flow.
  location: header
  name: API key (Bearer)
  type: apiKey
- evidence: 'Send the key as `Authorization: Bearer <key>` or `x-api-key: <key>`.'
  header: x-api-key
  how_to_obtain: Create a key in the dashboard under API Keys or via the self‑serve email‑code sign‑up flow.
  location: header
  name: API key (x-api-key)
  type: apiKey
slug: bordfeed-authentication
source_filename: bordfeed-authentication.yml
source_heading: Authentication Profile
source_url: https://bordfeed.com/auth.md
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://bordfeed.com/auth.md\nsources:\n- https://bordfeed.com/auth.md\n- https://bordfeed.com/docs.md\n- https://bordfeed.com/docs\ndescription: Authentication methods for Bordfeed API\nschemes:\n- type: oauth2\n  name: OAuth 2.1 PKCE\n  evidence: Sign in with OAuth 2.1 and PKCE.\n  flows:\n  - authorization_code\n  how_to_obtain: Use a client ID metadata document or dynamic client registration; the human signs in with Google or an emailed link and picks\n    an organization.\n- type: apiKey\n  name: API key (Bearer)\n  evidence: 'Send the key as `Authorization: Bearer <key>` or `x-api-key: <key>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the dashboard under API Keys or via the self‑serve email‑code sign‑up flow.\n- type: apiKey\n  name: API key (x-api-key)\n  evidence: 'Send the key as `Authorization: Bearer <key>` or `x-api-key: <key>`.'\n\
  \  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in the dashboard under API Keys or via the self‑serve email‑code sign‑up flow.\ndocs: https://bordfeed.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/bordfeed/authentication/bordfeed-authentication.yml
summary_line: 3 schemes
tags:
- Job Data
- Recruiting
- Webhook
- MCP
---
