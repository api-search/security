---
anonymous_access: true
api_key_in: []
api_specs:
- filename: exniche-com-check-api-openapi.yml
  format: yaml
  label: exNiche Check API
  slug: exniche-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-check-api-openapi.yml
- filename: exniche-com-gaps-api-openapi.yml
  format: yaml
  label: exNiche Gaps API
  slug: exniche-com-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-gaps-api-openapi.yml
- filename: exniche-com-keys-api-openapi.yml
  format: yaml
  label: exNiche Keys API
  slug: exniche-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-keys-api-openapi.yml
- filename: exniche-com-live-api-openapi.yml
  format: yaml
  label: exNiche Live API
  slug: exniche-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-live-api-openapi.yml
- filename: exniche-com-requests-api-openapi.yml
  format: yaml
  label: exNiche Requests API
  slug: exniche-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-requests-api-openapi.yml
- filename: exniche-com-retailers-api-openapi.yml
  format: yaml
  label: exNiche Retailers API
  slug: exniche-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-retailers-api-openapi.yml
- filename: exniche-com-search-api-openapi.yml
  format: yaml
  label: exNiche Search API
  slug: exniche-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: exNiche Authentication
name_suffix: Authentication
oauth_flows: []
overview: exNiche secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: exNiche
provider_slug: exniche-com
scheme_count: 3
schemes:
- description: Free API key from POST /v1/keys
  header: 'Authorization: Bearer <key>'
  issuance: POST https://exniche.com/v1/keys, no email, no card; shown once; 3 keys per address per day
  key_prefix: exn_
  name: workspaceKey
  scheme: bearer
  sources:
  - openapi/exniche-com-openapi.yml
  - https://exniche.com/agents
  type: http
- description: GET /v1/live/search and /v1/live/check reply HTTP 402 with the price; paid in USDC on Base over x402, no key or account.
  name: x402
  sources:
  - https://exniche.com/v1/openapi.json
  - https://exniche.com/gateway
  type: payment
- description: The MCP endpoint https://exniche.com/mcp needs no auth; the optional Bearer key is accepted on MCP calls too.
  name: mcp-none
  sources:
  - https://exniche.com/agents
  type: none
slug: exniche-com-authentication
source_filename: exniche-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://exniche.com/agents\ndocs: https://exniche.com/agents\nsummary:\n  types:\n  - http\n  required: false\n  note: No key is needed for any free REST or MCP call (shared allowance per network address). An optional free key gives an agent its own 1,000 calls a month. Paid /v1/live/* calls are settled per call over x402 (USDC) with no key or account.\nschemes:\n- name: workspaceKey\n  type: http\n  scheme: bearer\n  description: Free API key from POST /v1/keys\n  key_prefix: exn_\n  header: 'Authorization: Bearer <key>'\n  issuance: 'POST https://exniche.com/v1/keys, no email, no card; shown once; 3 keys per address per day'\n  sources:\n  - openapi/exniche-com-openapi.yml\n  - https://exniche.com/agents\n- name: x402\n  type: payment\n  description: GET /v1/live/search and /v1/live/check reply HTTP 402 with the price; paid in USDC on Base over x402, no key or account.\n  sources:\n  - https://exniche.com/v1/openapi.json\n\
  \  - https://exniche.com/gateway\n- name: mcp-none\n  type: none\n  description: The MCP endpoint https://exniche.com/mcp needs no auth; the optional Bearer key is accepted on MCP calls too.\n  sources:\n  - https://exniche.com/agents\n"
source_yaml_url: https://artifacts.apis.io/exniche-com/authentication/exniche-com-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Shopping
- Product Search
- E-Commerce
- Price Tracking
- AI Agents
- MCP
- Retail
---
