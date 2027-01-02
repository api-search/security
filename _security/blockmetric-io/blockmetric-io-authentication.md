---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: blockmetric-io-liquidations-api-openapi.yml
  format: yaml
  label: Blockmetric Liquidations API
  slug: blockmetric-io-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-liquidations-api-openapi.yml
- filename: blockmetric-io-markets-api-openapi.yml
  format: yaml
  label: Blockmetric Markets API
  slug: blockmetric-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-markets-api-openapi.yml
- filename: blockmetric-io-meta-api-openapi.yml
  format: yaml
  label: Blockmetric Meta API
  slug: blockmetric-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-meta-api-openapi.yml
- filename: blockmetric-io-order-flow-api-openapi.yml
  format: yaml
  label: Blockmetric Order flow API
  slug: blockmetric-io-order-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-order-flow-api-openapi.yml
- filename: blockmetric-io-radar-api-openapi.yml
  format: yaml
  label: Blockmetric Radar API
  slug: blockmetric-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-radar-api-openapi.yml
- filename: blockmetric-io-realtime-api-openapi.yml
  format: yaml
  label: Blockmetric Realtime API
  slug: blockmetric-io-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-realtime-api-openapi.yml
- filename: blockmetric-io-whales-api-openapi.yml
  format: yaml
  label: Blockmetric Whales API
  slug: blockmetric-io-whales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-whales-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Blockmetric Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blockmetric secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Blockmetric
provider_slug: blockmetric-io
scheme_count: 3
schemes:
- bearerFormat: bm_live_ + 50 base58 characters (44 random + 6 checksum)
  description: 'Authorization: Bearer <key>'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/blockmetric-io-openapi.yml
  type: http
- description: Alternative to the Authorization header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/blockmetric-io-openapi.yml
  type: apiKey
- description: 'Keyless access without a key: send the value `public`. Free-tier data with 24 h of history, non-commercial, a trial of 25 requests a day per IP address (10 a minute); after that 401 `key_required` until 00:00 UTC.'
  in: header
  name: keylessAccess
  parameter: x-blockmetric-access
  sources:
  - openapi/blockmetric-io-openapi.yml
  type: apiKey
slug: blockmetric-io-authentication
source_filename: blockmetric-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://blockmetric.io/docs/api/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: bm_live_ + 50 base58 characters (44 random + 6 checksum)\n  description: 'Authorization: Bearer <key>'\n  sources:\n  - openapi/blockmetric-io-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Alternative to the Authorization header.\n  sources:\n  - openapi/blockmetric-io-openapi.yml\n- name: keylessAccess\n  type: apiKey\n  in: header\n  parameter: x-blockmetric-access\n  description: 'Keyless access without a key: send the value `public`. Free-tier data with 24 h of history, non-commercial, a trial of 25 requests a day per IP address (10 a minute); after that 401 `key_required` until 00:00\n    UTC.'\n  sources:\n  - openapi/blockmetric-io-openapi.yml\ndocs: https://blockmetric.io/docs/api/authentication\n\
  key_management:\n  console: https://blockmetric.io/account/api\n  prefix: bm_live_\n  format: bm_live_ + 50 base58 characters (44 random + 6 checksum)\n  shown_once: true\n  env_var: BLOCKMETRIC_API_KEY\n  key_in_url: refused with 400\n  restrictions:\n  - IP allowlist (403 ip_not_allowed)\n  - allowed browser origins (403 origin_not_allowed)\n  - 'scopes: node gateway vs /api/v1 (403 scope_required)'\nkeyless:\n  header: 'X-Blockmetric-Access: public'\n  limits: a trial of 25 requests/day and 10/min per IP, then 401 key_required\n  mcp: the remote MCP server works without a key (60 API requests a minute and 3,000 a day per IP)\nagent_signup: Automated account registration by bots is not supported; an agent asks its user to create a key and pass it on (https://blockmetric.io/auth.md).\ndocs_agents: https://blockmetric.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/blockmetric-io/authentication/blockmetric-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Cryptocurrency
- Derivatives
- Market Data
- Liquidations
- Blockchain
- Trading
- MCP
---
