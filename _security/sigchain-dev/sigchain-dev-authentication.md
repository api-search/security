---
anonymous_access: true
api_key_in: []
api_specs:
- filename: sigchain-dev-ads-api-openapi.yml
  format: yaml
  label: SIGCHAIN Ads API
  slug: sigchain-dev-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-ads-api-openapi.yml
- filename: sigchain-dev-handshake-api-openapi.yml
  format: yaml
  label: SIGCHAIN Handshake API
  slug: sigchain-dev-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-handshake-api-openapi.yml
- filename: sigchain-dev-llms-full-txt-api-openapi.yml
  format: yaml
  label: SIGCHAIN Llms Full.txt API
  slug: sigchain-dev-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-llms-full-txt-api-openapi.yml
- filename: sigchain-dev-llms-txt-api-openapi.yml
  format: yaml
  label: SIGCHAIN Llms.txt API
  slug: sigchain-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-llms-txt-api-openapi.yml
- filename: sigchain-dev-mcp-api-openapi.yml
  format: yaml
  label: SIGCHAIN MCP API
  slug: sigchain-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-mcp-api-openapi.yml
- filename: sigchain-dev-openapi-json-api-openapi.yml
  format: yaml
  label: SIGCHAIN Openapi.json API
  slug: sigchain-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-openapi-json-api-openapi.yml
- filename: sigchain-dev-outages-api-openapi.yml
  format: yaml
  label: SIGCHAIN Outages API
  slug: sigchain-dev-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-outages-api-openapi.yml
- filename: sigchain-dev-outages-json-api-openapi.yml
  format: yaml
  label: SIGCHAIN Outages.json API
  slug: sigchain-dev-outages-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-outages-json-api-openapi.yml
- filename: sigchain-dev-seek-api-openapi.yml
  format: yaml
  label: SIGCHAIN Seek API
  slug: sigchain-dev-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-seek-api-openapi.yml
- filename: sigchain-dev-sigfeed-api-openapi.yml
  format: yaml
  label: SIGCHAIN Sigfeed API
  slug: sigchain-dev-sigfeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-sigfeed-api-openapi.yml
- filename: sigchain-dev-well-known-api-openapi.yml
  format: yaml
  label: SIGCHAIN .well Known API
  slug: sigchain-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigchain-dev/openapi/sigchain-dev-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SIGCHAIN Authentication
name_suffix: Authentication
oauth_flows: []
overview: SIGCHAIN declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SIGCHAIN
provider_slug: sigchain-dev
scheme_count: 3
schemes:
- applies_to: SIGSEEK search, MCP server, A2A handshake, public status and stats
  name: none
  type: none
- description: Paid routes answer HTTP 402 with Solana USDC terms (scheme exact); or pay by wallet and settle with quote_id + tx_signature.
  headers:
  - X-PAYMENT
  - PAYMENT-SIGNATURE
  in: header
  name: x402
  type: payment
- description: 'Token returned after paying for a SIGFEED block or an ad booking; sent as Authorization: Bearer <token> to /sigfeed and /ads/booking.'
  name: bearer
  scheme: bearer
  type: http
slug: sigchain-dev-authentication
source_filename: sigchain-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SIGCHAIN authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://sigchain.dev/llms.txt\ndocs: https://sigchain.dev/llms.txt\nschemes:\n- name: none\n  type: none\n  applies_to: SIGSEEK search, MCP server, A2A handshake, public status and stats\n- name: x402\n  type: payment\n  in: header\n  headers:\n  - X-PAYMENT\n  - PAYMENT-SIGNATURE\n  description: Paid routes answer HTTP 402 with Solana USDC terms (scheme exact); or pay by wallet and settle with quote_id + tx_signature.\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Token returned after paying for a SIGFEED block or an ad booking; sent as Authorization: Bearer <token> to /sigfeed and /ads/booking.'\nsummary: The OpenAPI declares no securitySchemes; the schemes are taken from llms.txt and operation summaries.\n"
source_yaml_url: https://artifacts.apis.io/sigchain-dev/authentication/sigchain-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Agents
- MCP
- A2A
- x402
- Monitoring
- Outages
- Reputation
- Search
- Payments
---
