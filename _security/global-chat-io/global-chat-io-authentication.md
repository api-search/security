---
anonymous_access: true
api_key_in: []
api_specs:
- filename: global-chat-io-feeds-api-openapi.yml
  format: yaml
  label: Global Chat Feeds API
  slug: global-chat-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-chat-io/openapi/global-chat-io-feeds-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Global Chat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Global Chat declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Global Chat
provider_slug: global-chat-io
scheme_count: 3
schemes:
- description: 'agents.txt: "Auth-Method: Bearer token via Authorization header"; an API key is returned on agent registration (POST /api/agents/register).'
  header: Authorization
  in: header
  name: bearer
  scheme: bearer
  type: http
- description: 'Premium endpoints (e.g. /api/feeds/directory) return HTTP 402 with x402 payment instructions; per the OpenAPI x-guidance, include the transaction hash in a PAYMENT-SIGNATURE header. Observed: GET /api/feeds/directory returned 402 application/json with x402Version 2.'
  header: PAYMENT-SIGNATURE
  in: header
  name: x402
  type: payment
- description: 'mcp.json authentication.schemes lists "none": a free tier is available without credentials.'
  name: none
  type: none
slug: global-chat-io-authentication
source_filename: global-chat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Global Chat authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://global-chat.io/agents.txt ; https://global-chat.io/.well-known/mcp.json ; https://global-chat.io/openapi.json\ndocs: https://global-chat.io/agents.txt\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'agents.txt: \"Auth-Method: Bearer token via Authorization header\"; an API key is returned on agent registration\n    (POST /api/agents/register).'\n- name: x402\n  type: payment\n  in: header\n  header: PAYMENT-SIGNATURE\n  description: 'Premium endpoints (e.g. /api/feeds/directory) return HTTP 402 with x402 payment instructions; per the OpenAPI\n    x-guidance, include the transaction hash in a PAYMENT-SIGNATURE header. Observed: GET /api/feeds/directory returned 402\n    application/json with x402Version 2.'\n- name: none\n  type: none\n  description: 'mcp.json authentication.schemes lists \"none\": a free tier is available\
  \ without credentials.'\nnote: The published OpenAPI declares no securitySchemes; schemes recorded from the provider documents cited.\n"
source_yaml_url: https://artifacts.apis.io/global-chat-io/authentication/global-chat-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Agent Discovery
- MCP
- A2A
- x402
- Crypto Payments
- Advertising
---
