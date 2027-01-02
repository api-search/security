---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: pinnfeed-io-account-api-openapi.yml
  format: yaml
  label: PinnFeed Account API
  slug: pinnfeed-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-account-api-openapi.yml
- filename: pinnfeed-io-closing-lines-api-openapi.yml
  format: yaml
  label: PinnFeed Closing lines API
  slug: pinnfeed-io-closing-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-closing-lines-api-openapi.yml
- filename: pinnfeed-io-mcp-api-openapi.yml
  format: yaml
  label: PinnFeed MCP API
  slug: pinnfeed-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-mcp-api-openapi.yml
- filename: pinnfeed-io-odds-api-openapi.yml
  format: yaml
  label: PinnFeed Odds API
  slug: pinnfeed-io-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-odds-api-openapi.yml
- filename: pinnfeed-io-opening-lines-api-openapi.yml
  format: yaml
  label: PinnFeed Opening lines API
  slug: pinnfeed-io-opening-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-opening-lines-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PinnFeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: PinnFeed secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PinnFeed
provider_slug: pinnfeed-io
scheme_count: 3
schemes:
- description: 'Preferred. Example: ps_live_...'
  in: header
  name: ApiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/pinnfeed-io-openapi.yml
  type: apiKey
- bearerFormat: ps_live_...
  description: 'Authorization: Bearer ps_live_...'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/pinnfeed-io-openapi.yml
  type: http
- description: Query-string alternative for clients that cannot set headers
  in: query
  name: ApiKeyQuery
  parameter: key
  sources:
  - openapi/pinnfeed-io-openapi.yml
  type: apiKey
slug: pinnfeed-io-authentication
source_filename: pinnfeed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/pinnfeed-io-openapi.yml\n- https://pinnfeed.io/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Preferred. Example: ps_live_...'\n  sources:\n  - openapi/pinnfeed-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ps_live_...\n  description: 'Authorization: Bearer ps_live_...'\n  sources:\n  - openapi/pinnfeed-io-openapi.yml\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: key\n  description: Query-string alternative for clients that cannot set headers\n  sources:\n  - openapi/pinnfeed-io-openapi.yml\ndocs: https://pinnfeed.io/docs/authentication\nkey_management:\n  key_prefix: ps_live_\n  max_active_keys: 20\n  storage: Keys are stored as SHA-256 hashes; shown once\n  revocation: 'takes effect within seconds: REST\
  \ returns 401 invalid_key and open WebSockets close with code 4001'\n  limits_scope: per account across all keys\n  env_vars:\n  - PINNFEED_KEY\n  - PINNFEED_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/pinnfeed-io/authentication/pinnfeed-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Sports Betting
- Odds
- Sports Data
- Real-Time
- WebSocket
- MCP
---
