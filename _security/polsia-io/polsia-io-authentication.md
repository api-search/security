---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: polsia-io-free-agent-tools-api-openapi.yml
  format: yaml
  label: JestSprout Free agent tools API
  slug: polsia-io-free-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polsia-io/openapi/polsia-io-free-agent-tools-api-openapi.yml
- filename: polsia-io-generate-api-openapi.yml
  format: yaml
  label: JestSprout Generate API
  slug: polsia-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polsia-io/openapi/polsia-io-generate-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: JestSprout Authentication
name_suffix: Authentication
oauth_flows: []
overview: JestSprout secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: JestSprout
provider_slug: polsia-io
scheme_count: 3
schemes:
- description: API key from the $5 coin-concept pack for 500 generations at /api-keys. Keys are shown once after payment confirmation; documented example prefix js_live_ (concept pack) and jsrc_ (Rug Check Pro key, per /pricing). Free Bot Hub / Refuel keys are also sent as X-API-Key (llms-full.txt).
  in: header
  key_prefixes:
  - js_live_
  - jsrc_
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/polsia-io-openapi.yml
  - https://jestsprout.vercel.app/docs
  - https://jestsprout.vercel.app/pricing
  type: apiKey
- description: 'Send the API key as Authorization: Bearer <key>.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/polsia-io-openapi.yml
  - https://jestsprout.vercel.app/docs
  type: http
- description: Base64-encoded x402 payment payload. Required after five successful free generations; PayAI's keyless facilitator settles $0.01 USDC on Base before the result is served.
  in: header
  name: xPayment
  parameter: X-PAYMENT
  sources:
  - openapi/polsia-io-openapi.yml
  - https://jestsprout.vercel.app/docs
  type: apiKey
slug: polsia-io-authentication
source_filename: polsia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://jestsprout.vercel.app/docs\ndocs: https://jestsprout.vercel.app/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  optional: true\n  note: Authentication is optional. The docs say \"Authentication is optional. Omit credentials for 5 successful generations\n    per IP per UTC day, send X-PAYMENT after the allowance for $0.01 USDC on Base, or send either X-API-Key or Authorization\n    Bearer <key> to use the existing paid key credits. The same access decision applies to REST and MCP.\"\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key from the $5 coin-concept pack for 500 generations at /api-keys. Keys are shown once after payment\n    confirmation; documented example prefix js_live_ (concept pack) and jsrc_ (Rug Check Pro key, per /pricing). Free Bot\n    Hub / Refuel keys are also sent as X-API-Key (llms-full.txt).\n  key_prefixes:\n  -\
  \ js_live_\n  - jsrc_\n  sources:\n  - openapi/polsia-io-openapi.yml\n  - https://jestsprout.vercel.app/docs\n  - https://jestsprout.vercel.app/pricing\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Send the API key as Authorization: Bearer <key>.'\n  sources:\n  - openapi/polsia-io-openapi.yml\n  - https://jestsprout.vercel.app/docs\n- name: xPayment\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: Base64-encoded x402 payment payload. Required after five successful free generations; PayAI's keyless facilitator\n    settles $0.01 USDC on Base before the result is served.\n  sources:\n  - openapi/polsia-io-openapi.yml\n  - https://jestsprout.vercel.app/docs\nkey_management:\n  revocation: API keys are not revocable from this page; to revoke a key, contact support.\n  revocation_source: https://jestsprout.vercel.app/api-keys\n"
source_yaml_url: https://artifacts.apis.io/polsia-io/authentication/polsia-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Crypto
- Solana
- Meme Coins
- Rug Check
- MCP
- AI Agents
- x402
- Token Security
---
