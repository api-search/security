---
anonymous_access: false
api_key_in:
- header
- body
api_specs:
- filename: centralcommand-io-ai-api-openapi.yml
  format: yaml
  label: Central Command AI API
  slug: centralcommand-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-ai-api-openapi.yml
- filename: centralcommand-io-execution-api-openapi.yml
  format: yaml
  label: Central Command Execution API
  slug: centralcommand-io-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-execution-api-openapi.yml
- filename: centralcommand-io-market-data-api-openapi.yml
  format: yaml
  label: Central Command Market Data API
  slug: centralcommand-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-market-data-api-openapi.yml
- filename: centralcommand-io-signals-api-openapi.yml
  format: yaml
  label: Central Command Signals API
  slug: centralcommand-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-signals-api-openapi.yml
- filename: centralcommand-io-strategy-api-openapi.yml
  format: yaml
  label: Central Command Strategy API
  slug: centralcommand-io-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-strategy-api-openapi.yml
- filename: centralcommand-io-web3-api-openapi.yml
  format: yaml
  label: Central Command Web3 API
  slug: centralcommand-io-web3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-web3-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Central Command Authentication
name_suffix: Authentication
oauth_flows: []
overview: Central Command secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Central Command
provider_slug: centralcommand-io
scheme_count: 4
schemes:
- description: Your x402 API key obtained from /register
  docs_quote: Include a Bearer JWT from your session, or an `X-Api-Key` for agent access. The anon key grants public read access.
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/centralcommand-io-openapi.yml
  - https://centralcommand.io/docs/api-reference
  type: apiKey
- bearerFormat: JWT
  description: Bearer JWT from a signed-in Central Command session; documented in prose, not declared in the OpenAPI.
  name: sessionJwt
  scheme: bearer
  sources:
  - https://centralcommand.io/docs/api-reference
  type: http
- description: No-account pay-per-call. Calling without a key returns HTTP 402 with x402 `accepts` (Base USDC); settle and retry with `X-PAYMENT` (or `__x_payment`). The MCP server falls back to this flow when no key is sent.
  header: X-PAYMENT
  name: x402Payment
  sources:
  - https://centralcommand.io/llms.txt
  - https://centralcommand.io/docs/mcp-integrations
  type: payment
- description: 'Signal API: the bot''s unique `bot_id` in the JSON body routes the signal and is the authentication; no Bearer token or API-key header. An optional per-bot signal password can be added.'
  in: body
  name: signalBotId
  parameter: bot_id
  sources:
  - https://centralcommand.io/docs/signal-api
  type: apiKey
slug: centralcommand-io-authentication
source_filename: centralcommand-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://centralcommand.io/docs/api-reference\ndocs: https://centralcommand.io/docs/api-reference\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - body\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your x402 API key obtained from /register\n  docs_quote: Include a Bearer JWT from your session, or an `X-Api-Key` for agent\n    access. The anon key grants public read access.\n  sources:\n  - openapi/centralcommand-io-openapi.yml\n  - https://centralcommand.io/docs/api-reference\n- name: sessionJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Bearer JWT from a signed-in Central Command session; documented in\n    prose, not declared in the OpenAPI.\n  sources:\n  - https://centralcommand.io/docs/api-reference\n- name: x402Payment\n  type: payment\n  header: X-PAYMENT\n  description: No-account pay-per-call. Calling without a key returns\
  \ HTTP 402 with\n    x402 `accepts` (Base USDC); settle and retry with `X-PAYMENT` (or `__x_payment`).\n    The MCP server falls back to this flow when no key is sent.\n  sources:\n  - https://centralcommand.io/llms.txt\n  - https://centralcommand.io/docs/mcp-integrations\n- name: signalBotId\n  type: apiKey\n  in: body\n  parameter: bot_id\n  description: 'Signal API: the bot''s unique `bot_id` in the JSON body routes the\n    signal and is the authentication; no Bearer token or API-key header. An optional\n    per-bot signal password can be added.'\n  sources:\n  - https://centralcommand.io/docs/signal-api\nnotes: MCP clients that cannot send custom headers may pass the agent key in the server\n  URL (docs/mcp-integrations). Exchange access uses the member's BloFin API key, held\n  server-side and never given withdrawal permission.\ndocs_pages:\n- https://centralcommand.io/docs/mcp-integrations\n- https://centralcommand.io/docs/signal-api\n"
source_yaml_url: https://artifacts.apis.io/centralcommand-io/authentication/centralcommand-io-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Cryptocurrency
- Trading
- AI Agents
- MCP
- Market Data
- x402
---
