---
anonymous_access: true
api_key_in: []
api_specs:
- filename: tikpump-video-actions-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed Actions API
  slug: tikpump-video-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-actions-api-openapi.yml
- filename: tikpump-video-feed-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed Feed API
  slug: tikpump-video-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-feed-api-openapi.yml
- filename: tikpump-video-health-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed Health API
  slug: tikpump-video-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-health-api-openapi.yml
- filename: tikpump-video-x402-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed X402 API
  slug: tikpump-video-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TikPump Live Launch Feed Authentication
name_suffix: Authentication
oauth_flows: []
overview: TikPump Live Launch Feed declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TikPump Live Launch Feed
provider_slug: tikpump-video
scheme_count: 2
schemes:
- applies_to: free read endpoints (GET /api/feed, /actions.json, /api/actions/*, /api/health) and MCP initialize/tools/list
  type: none
- applies_to:
  - POST /api/x402/trends-velocity
  - POST /api/x402/clip-card
  description: Payment-as-authentication. The endpoint answers HTTP 402 with payment requirements; the caller pays in Solana USDC, Base USDC or X Layer USDt0 and resubmits with a PAYMENT-SIGNATURE payload, which TikPump forwards to an x402 facilitator (PayAI, Kobaru or Ultravioleta) for verification.
  discovery: https://tikpump.video/.well-known/x402.json
  type: x402
  version: 2
slug: tikpump-video-authentication
source_filename: tikpump-video-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: [https://tikpump.video/llms.txt, https://tikpump.video/.well-known/x402.json, https://tikpump.video/privacy]\nschemes:\n- type: none\n  applies_to: free read endpoints (GET /api/feed, /actions.json, /api/actions/*, /api/health) and MCP initialize/tools/list\n- type: x402\n  version: 2\n  applies_to: [POST /api/x402/trends-velocity, POST /api/x402/clip-card]\n  description: Payment-as-authentication. The endpoint answers HTTP 402 with payment requirements; the caller pays in Solana USDC, Base USDC or X Layer USDt0 and resubmits with a PAYMENT-SIGNATURE payload, which TikPump forwards to an x402 facilitator (PayAI, Kobaru or Ultravioleta) for verification.\n  discovery: https://tikpump.video/.well-known/x402.json\nnote: openapi.json declares no securitySchemes; no API keys, OAuth or accounts are documented.\n"
source_yaml_url: https://artifacts.apis.io/tikpump-video/authentication/tikpump-video-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Solana
- Cryptocurrency
- Video
- MCP
- x402
- A2A
- Blinks
- Trends
---
