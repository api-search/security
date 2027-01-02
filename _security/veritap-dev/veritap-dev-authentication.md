---
anonymous_access: true
api_key_in: []
api_specs:
- filename: veritap-dev-e2e-api-openapi.yml
  format: yaml
  label: Veritap E2e API
  slug: veritap-dev-e2e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-e2e-api-openapi.yml
- filename: veritap-dev-health-api-openapi.yml
  format: yaml
  label: Veritap Health API
  slug: veritap-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-health-api-openapi.yml
- filename: veritap-dev-mailbox-api-openapi.yml
  format: yaml
  label: Veritap Mailbox API
  slug: veritap-dev-mailbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-mailbox-api-openapi.yml
- filename: veritap-dev-mcp-api-openapi.yml
  format: yaml
  label: Veritap MCP API
  slug: veritap-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-mcp-api-openapi.yml
- filename: veritap-dev-storage-api-openapi.yml
  format: yaml
  label: Veritap Storage API
  slug: veritap-dev-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-storage-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Veritap Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veritap declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Veritap
provider_slug: veritap-dev
scheme_count: 3
schemes:
- api: Veritap Verify
  description: Free, no auth.
  type: none
- api: Veritap Locker
  description: fetch a nonce, sign the EXACT nonce string with EIP-191 personal_sign, then send { nonce, signature } in the JSON body. Each nonce is single-use.
  fields:
  - nonce
  - signature
  in: body
  name: EIP-191 wallet signature
  nonce_endpoint: GET /v1/nonce?address=0x…
  nonce_ttl: 5 minutes
  type: custom
- api: Veritap Locker
  asset: USDC
  description: Call a paid endpoint without payment -> 402 with accepts[]; sign an EIP-3009 transferWithAuthorization and retry with it base64-encoded in PAYMENT-SIGNATURE.
  headers:
  - PAYMENT-REQUIRED
  - PAYMENT-SIGNATURE
  - PAYMENT-RESPONSE
  name: x402 v2
  network: eip155:8453 (Base)
  type: payment
slug: veritap-dev-authentication
source_filename: veritap-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Veritap authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://veritap.dev/llms.txt\n- https://locker.veritap.dev/llms.txt\n- https://locker.veritap.dev/docs\ndocs: https://locker.veritap.dev/docs\nsummary: 'Neither published OpenAPI declares securitySchemes. Verify is free with no authentication. Locker has no accounts or API keys: the wallet\n  is the account; authenticated calls carry a single-use nonce signed with EIP-191 personal_sign in the JSON body, and paid calls use x402 v2.'\nschemes:\n- api: Veritap Verify\n  type: none\n  description: Free, no auth.\n- api: Veritap Locker\n  type: custom\n  name: EIP-191 wallet signature\n  in: body\n  fields:\n  - nonce\n  - signature\n  nonce_endpoint: GET /v1/nonce?address=0x…\n  nonce_ttl: 5 minutes\n  description: fetch a nonce, sign the EXACT nonce string with EIP-191 personal_sign, then send { nonce, signature } in the JSON body. Each nonce\n    is single-use.\n- api: Veritap Locker\n  type:\
  \ payment\n  name: x402 v2\n  headers:\n  - PAYMENT-REQUIRED\n  - PAYMENT-SIGNATURE\n  - PAYMENT-RESPONSE\n  network: eip155:8453 (Base)\n  asset: USDC\n  description: Call a paid endpoint without payment -> 402 with accepts[]; sign an EIP-3009 transferWithAuthorization and retry with it base64-encoded\n    in PAYMENT-SIGNATURE.\n"
source_yaml_url: https://artifacts.apis.io/veritap-dev/authentication/veritap-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- AI Agents
- Verification
- Agent Memory
- x402
- Payments
- Open Source
---
