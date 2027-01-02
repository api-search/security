---
anonymous_access: true
api_key_in: []
api_specs:
- filename: lping-fun-build-tx-api-openapi.yml
  format: yaml
  label: LP Gobbler Build Tx API
  slug: lping-fun-build-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-build-tx-api-openapi.yml
- filename: lping-fun-composing-md-api-openapi.yml
  format: yaml
  label: LP Gobbler COMPOSING.md API
  slug: lping-fun-composing-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-composing-md-api-openapi.yml
- filename: lping-fun-game-api-openapi.yml
  format: yaml
  label: LP Gobbler Game API
  slug: lping-fun-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-game-api-openapi.yml
- filename: lping-fun-games-api-openapi.yml
  format: yaml
  label: LP Gobbler Games API
  slug: lping-fun-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-games-api-openapi.yml
- filename: lping-fun-holosol-claim-api-openapi.yml
  format: yaml
  label: LP Gobbler Holosol Claim API
  slug: lping-fun-holosol-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-holosol-claim-api-openapi.yml
- filename: lping-fun-llms-full-txt-api-openapi.yml
  format: yaml
  label: LP Gobbler Llms Full.txt API
  slug: lping-fun-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-llms-full-txt-api-openapi.yml
- filename: lping-fun-mcp-api-openapi.yml
  format: yaml
  label: LP Gobbler MCP API
  slug: lping-fun-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-mcp-api-openapi.yml
- filename: lping-fun-og-spec-md-api-openapi.yml
  format: yaml
  label: LP Gobbler OG SPEC.md API
  slug: lping-fun-og-spec-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-og-spec-md-api-openapi.yml
- filename: lping-fun-quote-api-openapi.yml
  format: yaml
  label: LP Gobbler Quote API
  slug: lping-fun-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-quote-api-openapi.yml
- filename: lping-fun-record-lock-api-openapi.yml
  format: yaml
  label: LP Gobbler Record Lock API
  slug: lping-fun-record-lock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-record-lock-api-openapi.yml
- filename: lping-fun-rpc-api-openapi.yml
  format: yaml
  label: LP Gobbler Rpc API
  slug: lping-fun-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-rpc-api-openapi.yml
- filename: lping-fun-state-api-openapi.yml
  format: yaml
  label: LP Gobbler State API
  slug: lping-fun-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-state-api-openapi.yml
- filename: lping-fun-swig-lping-wallet-mv3-zip-api-openapi.yml
  format: yaml
  label: LP Gobbler Swig Lping Wallet Mv3.zip API
  slug: lping-fun-swig-lping-wallet-mv3-zip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-swig-lping-wallet-mv3-zip-api-openapi.yml
- filename: lping-fun-telemetry-api-openapi.yml
  format: yaml
  label: LP Gobbler Telemetry API
  slug: lping-fun-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-telemetry-api-openapi.yml
- filename: lping-fun-well-known-api-openapi.yml
  format: yaml
  label: LP Gobbler .well Known API
  slug: lping-fun-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-well-known-api-openapi.yml
- filename: lping-fun-health-api-openapi.yml
  format: yaml
  label: LP Gobbler Health API
  slug: lping-fun-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-health-api-openapi.yml
- filename: lping-fun-llms-txt-api-openapi.yml
  format: yaml
  label: LP Gobbler Llms.txt API
  slug: lping-fun-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-llms-txt-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LP Gobbler Authentication
name_suffix: Authentication
oauth_flows: []
overview: LP Gobbler declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LP Gobbler
provider_slug: lping-fun
scheme_count: 3
schemes:
- description: No OpenAPI securitySchemes are declared; free endpoints (scoreboard, health, telemetry, index) are anonymous and paid operations set security [].
  id: none
  type: none
- challenge_header: PAYMENT-REQUIRED
  description: Paid game endpoints answer 402 with a base64 x402 v2 payment requirement in PAYMENT-REQUIRED and return a settlement receipt in PAYMENT-RESPONSE.
  id: x402
  protocol: x402 v2
  receipt_header: PAYMENT-RESPONSE
  request_header: PAYMENT-SIGNATURE
  type: payment
- description: 'Zero-SDK universal session: fund the treasury, POST the txSig to https://holosol.xyz/x402/claim, then pass X-Holosol-Session: <token> (llms.txt).'
  id: holosol-session
  in: header
  name: X-Holosol-Session
  type: apiKey
slug: lping-fun-authentication
source_filename: lping-fun-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: LP Gobbler authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://lping.fun/openapi.json; https://lping.fun/llms.txt\ndocs: https://lping.fun/llms.txt\nschemes:\n- id: none\n  type: none\n  description: No OpenAPI securitySchemes are declared; free endpoints (scoreboard, health, telemetry, index) are anonymous and paid operations set security [].\n- id: x402\n  type: payment\n  protocol: x402 v2\n  request_header: PAYMENT-SIGNATURE\n  challenge_header: PAYMENT-REQUIRED\n  receipt_header: PAYMENT-RESPONSE\n  description: Paid game endpoints answer 402 with a base64 x402 v2 payment requirement in PAYMENT-REQUIRED and return a settlement receipt in PAYMENT-RESPONSE.\n- id: holosol-session\n  type: apiKey\n  in: header\n  name: X-Holosol-Session\n  description: 'Zero-SDK universal session: fund the treasury, POST the txSig to https://holosol.xyz/x402/claim, then pass X-Holosol-Session: <token> (llms.txt).'\nfree_trial: 3 free calls / 24h per IP\n"
source_yaml_url: https://artifacts.apis.io/lping-fun/authentication/lping-fun-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Solana
- DeFi
- Liquidity Provision
- MCP
- x402
- Cryptocurrency
- Blockchain
- Agents
---
