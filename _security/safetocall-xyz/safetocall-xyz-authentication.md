---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: safetocall-xyz-admin-sign-check-api-openapi.yml
  format: yaml
  label: SafeToCall Admin Sign Check API
  slug: safetocall-xyz-admin-sign-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-admin-sign-check-api-openapi.yml
- filename: safetocall-xyz-callsince-api-openapi.yml
  format: yaml
  label: SafeToCall Callsince API
  slug: safetocall-xyz-callsince-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-callsince-api-openapi.yml
- filename: safetocall-xyz-changed-since-api-openapi.yml
  format: yaml
  label: SafeToCall Changed Since API
  slug: safetocall-xyz-changed-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-changed-since-api-openapi.yml
- filename: safetocall-xyz-contract-check-api-openapi.yml
  format: yaml
  label: SafeToCall contract check API
  slug: safetocall-xyz-contract-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-contract-check-api-openapi.yml
- filename: safetocall-xyz-contract-risk-api-openapi.yml
  format: yaml
  label: SafeToCall contract risk API
  slug: safetocall-xyz-contract-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-contract-risk-api-openapi.yml
- filename: safetocall-xyz-free-tier-api-openapi.yml
  format: yaml
  label: SafeToCall Free Tier API
  slug: safetocall-xyz-free-tier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-free-tier-api-openapi.yml
- filename: safetocall-xyz-health-api-openapi.yml
  format: yaml
  label: SafeToCall Health API
  slug: safetocall-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-health-api-openapi.yml
- filename: safetocall-xyz-honeypot-api-openapi.yml
  format: yaml
  label: SafeToCall Honeypot API
  slug: safetocall-xyz-honeypot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-honeypot-api-openapi.yml
- filename: safetocall-xyz-keys-api-openapi.yml
  format: yaml
  label: SafeToCall Keys API
  slug: safetocall-xyz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-keys-api-openapi.yml
- filename: safetocall-xyz-llms-txt-api-openapi.yml
  format: yaml
  label: SafeToCall Llms.txt API
  slug: safetocall-xyz-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-llms-txt-api-openapi.yml
- filename: safetocall-xyz-packs-api-openapi.yml
  format: yaml
  label: SafeToCall Packs API
  slug: safetocall-xyz-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-packs-api-openapi.yml
- filename: safetocall-xyz-rug-check-api-openapi.yml
  format: yaml
  label: SafeToCall rug check API
  slug: safetocall-xyz-rug-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-rug-check-api-openapi.yml
- filename: safetocall-xyz-sample-api-openapi.yml
  format: yaml
  label: SafeToCall Sample API
  slug: safetocall-xyz-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-sample-api-openapi.yml
- filename: safetocall-xyz-signer-api-openapi.yml
  format: yaml
  label: SafeToCall Signer API
  slug: safetocall-xyz-signer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-signer-api-openapi.yml
- filename: safetocall-xyz-solana-api-openapi.yml
  format: yaml
  label: SafeToCall Solana API
  slug: safetocall-xyz-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-solana-api-openapi.yml
- filename: safetocall-xyz-token-risk-api-openapi.yml
  format: yaml
  label: SafeToCall token risk API
  slug: safetocall-xyz-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-token-risk-api-openapi.yml
- filename: safetocall-xyz-token-security-api-openapi.yml
  format: yaml
  label: SafeToCall token security API
  slug: safetocall-xyz-token-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-token-security-api-openapi.yml
- filename: safetocall-xyz-verify-api-openapi.yml
  format: yaml
  label: SafeToCall Verify API
  slug: safetocall-xyz-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetocall-xyz/openapi/safetocall-xyz-verify-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: SafeToCall Authentication
name_suffix: Authentication
oauth_flows: []
overview: SafeToCall secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SafeToCall
provider_slug: safetocall-xyz
scheme_count: 5
schemes:
- bearerFormat: stc_live_<random>
  description: 'Optional instead of x402: an API key with a pack of checks bought by card at https://safetocall.xyz/buy. A cached answer uses 1 check, a fresh one 2.5 (same price per check as x402); errors use nothing; too few checks left answers 402 (x402 still usable). Header X-API-Key is also accepted. Checks left: GET /v1/credits with the key. A free developer key (POST /v1/keys/free, stc_free_..., 100 checks'
  name: creditsBearer
  scheme: bearer
  sources:
  - openapi/safetocall-xyz-openapi.yml
  type: http
- description: v1,<subscription id>,<unix seconds>,<base64 HMAC-SHA256 of method, path, time and body with the subscription secret> (SPEC_CALLSINCE_v0.1 section 9.3); the secret is shown once, when the subscription is created
  in: header
  name: callsinceAuth
  parameter: Callsince-Auth
  sources:
  - openapi/safetocall-xyz-openapi.yml
  type: apiKey
- description: 'x402 v2 pay-per-call: no payment -> 402 + PAYMENT-REQUIRED (base64 JSON, accepts[] on eip155:8453); retry with PAYMENT-SIGNATURE. x402 v1 clients pay with header X-PAYMENT.'
  name: x402
  sources:
  - https://safetocall.xyz/llms.txt
  type: payment
- description: <address>:<YYYY-MM-DD>:<EIP-191 signature of "SafeToCall free tier|<checksummed address>|<YYYY-MM-DD>"> -- 5 calls per signing address per UTC day
  in: header
  name: freeTierSignature
  parameter: X-SafeToCall-Free
  sources:
  - https://safetocall.xyz/llms.txt
  type: apiKey
- description: remote MCP https://safetocall.xyz/mcp needs no auth; an API key on the connection upgrades to the full answer
  name: mcpAnonymous
  sources:
  - https://safetocall.xyz/llms.txt
  type: none
slug: safetocall-xyz-authentication
source_filename: safetocall-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://safetocall.xyz/llms.txt\n- https://safetocall.xyz/pricing\n- openapi/safetocall-xyz-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: creditsBearer\n  type: http\n  scheme: bearer\n  bearerFormat: stc_live_<random>\n  description: 'Optional instead of x402: an API key with a pack of checks bought by card at https://safetocall.xyz/buy. A cached answer uses 1 check, a fresh one 2.5 (same price per check as x402); errors use nothing; too few checks left answers 402 (x402 still usable). Header X-API-Key is also accepted. Checks left: GET /v1/credits with the key. A free developer key (POST /v1/keys/free, stc_free_..., 100 checks'\n  sources:\n  - openapi/safetocall-xyz-openapi.yml\n- name: callsinceAuth\n  type: apiKey\n  in: header\n  parameter: Callsince-Auth\n  description: v1,<subscription id>,<unix seconds>,<base64 HMAC-SHA256 of method, path, time and body with\
  \ the subscription secret> (SPEC_CALLSINCE_v0.1 section 9.3); the secret is shown once, when the subscription is created\n  sources:\n  - openapi/safetocall-xyz-openapi.yml\n- name: x402\n  type: payment\n  description: 'x402 v2 pay-per-call: no payment -> 402 + PAYMENT-REQUIRED (base64 JSON, accepts[] on eip155:8453); retry with PAYMENT-SIGNATURE. x402 v1 clients pay with header X-PAYMENT.'\n  sources:\n  - https://safetocall.xyz/llms.txt\n- name: freeTierSignature\n  type: apiKey\n  in: header\n  parameter: X-SafeToCall-Free\n  description: <address>:<YYYY-MM-DD>:<EIP-191 signature of \"SafeToCall free tier|<checksummed address>|<YYYY-MM-DD>\"> -- 5 calls per signing address per UTC day\n  sources:\n  - https://safetocall.xyz/llms.txt\n- name: mcpAnonymous\n  type: none\n  description: remote MCP https://safetocall.xyz/mcp needs no auth; an API key on the connection upgrades to the full answer\n  sources:\n  - https://safetocall.xyz/llms.txt\ndocs: https://safetocall.xyz/docs\n"
source_yaml_url: https://artifacts.apis.io/safetocall-xyz/authentication/safetocall-xyz-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- Blockchain
- Smart Contracts
- Security
- Risk Management
- AI Agents
- MCP
- x402
- Web3
- Cryptocurrency
---
