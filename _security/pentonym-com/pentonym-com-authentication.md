---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pentonym-com-account-api-openapi.yml
  format: yaml
  label: Pentonym Account API
  slug: pentonym-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-account-api-openapi.yml
- filename: pentonym-com-billing-api-openapi.yml
  format: yaml
  label: Pentonym Billing API
  slug: pentonym-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-billing-api-openapi.yml
- filename: pentonym-com-classify-api-openapi.yml
  format: yaml
  label: Pentonym Classify API
  slug: pentonym-com-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-classify-api-openapi.yml
- filename: pentonym-com-connect-api-openapi.yml
  format: yaml
  label: Pentonym Connect API
  slug: pentonym-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-connect-api-openapi.yml
- filename: pentonym-com-health-api-openapi.yml
  format: yaml
  label: Pentonym Health API
  slug: pentonym-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-health-api-openapi.yml
- filename: pentonym-com-matters-api-openapi.yml
  format: yaml
  label: Pentonym Matters API
  slug: pentonym-com-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-matters-api-openapi.yml
- filename: pentonym-com-mcp-api-openapi.yml
  format: yaml
  label: Pentonym MCP API
  slug: pentonym-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-mcp-api-openapi.yml
- filename: pentonym-com-oauth-api-openapi.yml
  format: yaml
  label: Pentonym OAuth API
  slug: pentonym-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-oauth-api-openapi.yml
- filename: pentonym-com-screen-api-openapi.yml
  format: yaml
  label: Pentonym Screen API
  slug: pentonym-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-screen-api-openapi.yml
- filename: pentonym-com-v-api-openapi.yml
  format: yaml
  label: Pentonym V API
  slug: pentonym-com-v-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-v-api-openapi.yml
- filename: pentonym-com-watch-api-openapi.yml
  format: yaml
  label: Pentonym Watch API
  slug: pentonym-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-watch-api-openapi.yml
- filename: pentonym-com-well-known-api-openapi.yml
  format: yaml
  label: Pentonym .well Known API
  slug: pentonym-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Pentonym Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pentonym secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pentonym
provider_slug: pentonym-com
scheme_count: 2
schemes:
- bearerFormat: pk_...
  description: 'Account API key from POST /v1/connect, sent as `Authorization: Bearer pk_…`.'
  name: BearerApiKey
  scheme: bearer
  sources:
  - openapi/pentonym-com-openapi.json
  type: http
- description: Opaque per-install token for the anonymous free tier (MCP clients / the web app).
  in: header
  name: InstallToken
  parameter: X-Pentonym-Install
  sources:
  - openapi/pentonym-com-openapi.json
  type: apiKey
slug: pentonym-com-authentication
source_filename: pentonym-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pentonym-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: pk_...\n  description: 'Account API key from POST /v1/connect, sent as `Authorization: Bearer pk_…`.'\n  sources:\n  - openapi/pentonym-com-openapi.json\n- name: InstallToken\n  type: apiKey\n  in: header\n  parameter: X-Pentonym-Install\n  description: Opaque per-install token for the anonymous free tier (MCP clients / the web app).\n  sources:\n  - openapi/pentonym-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pentonym-com/authentication/pentonym-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Trademarks
- Branding
- Clearance
---
