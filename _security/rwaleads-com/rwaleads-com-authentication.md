---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rwaleads-com-signals-api-openapi.yml
  format: yaml
  label: RWA Leads Signals API
  slug: rwaleads-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rwaleads-com/openapi/rwaleads-com-signals-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: RWA Leads Authentication
name_suffix: Authentication
oauth_flows: []
overview: RWA Leads declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: RWA Leads
provider_slug: rwaleads-com
scheme_count: 3
schemes:
- description: Unpaid calls return HTTP 402 with payment terms in the PAYMENT-REQUIRED header and JSON body (USDC on Base, eip155:8453, scheme exact); sign a USDC transfer authorisation and retry. First 3 calls per day per IP are free.
  docs: https://rwaleads.com/agents
  name: x402
  surface: /api/x402/signals, /api/x402/signal
  type: payment
- description: 'Pass a bearer token in the Authorization header. Account keys (prefix cs_live_) are created at /account/keys and can be revoked; a read-only demo token is accepted for signals, events and entities, never for leads (403). Observed: GET /api/v1/signals without a token returns 401.'
  docs: https://rwaleads.com/api-docs
  key_prefix: cs_live_
  name: bearerAuth
  scheme: bearer
  surface: /api/v1/*
  type: http
- description: MCP preview needs no sign-in; a Pro key passed as ?key=cs_live_... on the connector URL unlocks the uncapped feed.
  docs: https://rwaleads.com/agents
  in: query
  name: mcpKey
  param: key
  surface: https://rwaleads.com/api/mcp
  type: apiKey
slug: rwaleads-com-authentication
source_filename: rwaleads-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://rwaleads.com/api-docs; https://rwaleads.com/agents; https://rwaleads.com/openapi.json\nsummary: 'Three access paths: x402 pay-per-call (no account, HTTP 402 payment challenge) on the agent API, an account\n  bearer key on the JSON API, and an anonymous or key-unlocked remote MCP server. The published OpenAPI declares\n  no securitySchemes.'\nschemes:\n- name: x402\n  type: payment\n  surface: /api/x402/signals, /api/x402/signal\n  description: Unpaid calls return HTTP 402 with payment terms in the PAYMENT-REQUIRED header and JSON body (USDC\n    on Base, eip155:8453, scheme exact); sign a USDC transfer authorisation and retry. First 3 calls per day per\n    IP are free.\n  docs: https://rwaleads.com/agents\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  surface: /api/v1/*\n  description: 'Pass a bearer token in the Authorization header. Account keys (prefix cs_live_) are created at /account/keys\n    and can\
  \ be revoked; a read-only demo token is accepted for signals, events and entities, never for leads (403).\n    Observed: GET /api/v1/signals without a token returns 401.'\n  key_prefix: cs_live_\n  docs: https://rwaleads.com/api-docs\n- name: mcpKey\n  type: apiKey\n  in: query\n  param: key\n  surface: https://rwaleads.com/api/mcp\n  description: MCP preview needs no sign-in; a Pro key passed as ?key=cs_live_... on the connector URL unlocks the\n    uncapped feed.\n  docs: https://rwaleads.com/agents\ndocs: https://rwaleads.com/api-docs\n"
source_yaml_url: https://artifacts.apis.io/rwaleads-com/authentication/rwaleads-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Real World Assets
- Tokenization
- Lead Generation
- Financial Data
- MCP
- x402
- Market Intelligence
---
