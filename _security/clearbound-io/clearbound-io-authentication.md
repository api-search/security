---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: clearbound-io-check-api-openapi.yml
  format: yaml
  label: Clearbound Check API
  slug: clearbound-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbound-io/openapi/clearbound-io-check-api-openapi.yml
- filename: clearbound-io-mcp-api-openapi.yml
  format: yaml
  label: Clearbound MCP API
  slug: clearbound-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbound-io/openapi/clearbound-io-mcp-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Clearbound Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clearbound secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Clearbound
provider_slug: clearbound-io
scheme_count: 2
schemes:
- description: 'Clearbound Pro API key as Authorization: Bearer <key>'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/clearbound-io-openapi.yml
  type: http
- description: Clearbound Pro API key
  in: header
  name: apiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/clearbound-io-openapi.yml
  type: apiKey
slug: clearbound-io-authentication
source_filename: clearbound-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://clearbound.io/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Clearbound Pro API key as Authorization: Bearer <key>'\n  sources:\n  - openapi/clearbound-io-openapi.yml\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Clearbound Pro API key\n  sources:\n  - openapi/clearbound-io-openapi.yml\ndocs: https://clearbound.io/docs\nnotes: 'Authentication is optional. No key returns the free summary (tier: free); a Clearbound Pro key sent as Authorization: Bearer <key> or X-Api-Key returns the full packet (tier: full); invalid keys are rejected with 401. Pro credentials are emailed from support@clearbound.io within one business day after subscribing (manual fulfillment). Applies to both /api/check and the /mcp endpoint.'\nanonymous_access: true\n"
source_yaml_url: https://artifacts.apis.io/clearbound-io/authentication/clearbound-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Wildfire
- Compliance
- Real Estate
- Insurance
- Geospatial
- California
- Property Data
- MCP
---
