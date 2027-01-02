---
anonymous_access: false
api_key_in: []
api_specs:
- filename: axol-io-capabilities-api-openapi.yml
  format: yaml
  label: Axol Capabilities API
  slug: axol-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-capabilities-api-openapi.yml
- filename: axol-io-intents-api-openapi.yml
  format: yaml
  label: Axol Intents API
  slug: axol-io-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-intents-api-openapi.yml
- filename: axol-io-keys-api-openapi.yml
  format: yaml
  label: Axol Keys API
  slug: axol-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-keys-api-openapi.yml
- filename: axol-io-prices-api-openapi.yml
  format: yaml
  label: Axol Prices API
  slug: axol-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-prices-api-openapi.yml
- filename: axol-io-referrals-api-openapi.yml
  format: yaml
  label: Axol Referrals API
  slug: axol-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-referrals-api-openapi.yml
- filename: axol-io-settlements-api-openapi.yml
  format: yaml
  label: Axol Settlements API
  slug: axol-io-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-settlements-api-openapi.yml
- filename: axol-io-shielded-api-openapi.yml
  format: yaml
  label: Axol Shielded API
  slug: axol-io-shielded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-shielded-api-openapi.yml
- filename: axol-io-solver-api-openapi.yml
  format: yaml
  label: Axol Solver API
  slug: axol-io-solver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-solver-api-openapi.yml
- filename: axol-io-stealth-api-openapi.yml
  format: yaml
  label: Axol Stealth API
  slug: axol-io-stealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-stealth-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Axol Authentication
name_suffix: Authentication
oauth_flows: []
overview: Axol secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Axol
provider_slug: axol-io
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Passkey-issued JWT (browser) or wallet-signature JWT (agent). See `/api/auth/login/options` for the browser flow; agents use the wallet-signature path documented in `/.well-known/agents.json`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/axol-io-xochi-openapi.yml
  type: http
slug: axol-io-authentication
source_filename: axol-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://xochi.fi/.well-known/agents.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Passkey-issued JWT (browser) or wallet-signature JWT (agent). See `/api/auth/login/options` for the browser flow; agents use the wallet-signature path documented in `/.well-known/agents.json`.\n  sources:\n  - openapi/axol-io-xochi-openapi.yml\ndocs: https://xochi.fi/.well-known/agents.json\nnotes:\n- 'Wallet access: on POST /api/intent/execute the signed EIP-712 intent is the authentication; no Xochi ID and no x402 required.'\n- 'Wallet-scoped reads mint a wallet-bound session via https://api.xochi.fi/api/auth/wallet/challenge and the verify endpoint, then send the JWT as Authorization: Bearer.'\n- 'Guest: per-call x402 payment (X-PAYMENT header) as an alternative to a Bearer JWT on member-access routes.'\n- 'Mandate: a Member signs an EIP-712 delegation envelope\
  \ authorizing an agent wallet within scoped limits; revoked via POST /api/auth/mandate/revoke.'\nderived_from: openapi/axol-io-xochi-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/axol-io/authentication/axol-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Agentic Commerce
- Payments
- Blockchain
- MCP
- Elixir
- Open Source
- Zero Knowledge
---
