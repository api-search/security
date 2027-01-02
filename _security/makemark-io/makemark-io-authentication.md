---
anonymous_access: false
api_key_in: []
api_specs:
- filename: makemark-io-billing-api-openapi.yml
  format: yaml
  label: Mark Billing API
  slug: makemark-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-billing-api-openapi.yml
- filename: makemark-io-capture-api-openapi.yml
  format: yaml
  label: Mark Capture API
  slug: makemark-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-capture-api-openapi.yml
- filename: makemark-io-checkout-api-openapi.yml
  format: yaml
  label: Mark Checkout API
  slug: makemark-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-checkout-api-openapi.yml
- filename: makemark-io-details-api-openapi.yml
  format: yaml
  label: Mark Details API
  slug: makemark-io-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-details-api-openapi.yml
- filename: makemark-io-events-api-openapi.yml
  format: yaml
  label: Mark Events API
  slug: makemark-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-events-api-openapi.yml
- filename: makemark-io-identities-api-openapi.yml
  format: yaml
  label: Mark Identities API
  slug: makemark-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-identities-api-openapi.yml
- filename: makemark-io-keys-api-openapi.yml
  format: yaml
  label: Mark Keys API
  slug: makemark-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-keys-api-openapi.yml
- filename: makemark-io-libraries-api-openapi.yml
  format: yaml
  label: Mark Libraries API
  slug: makemark-io-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-libraries-api-openapi.yml
- filename: makemark-io-offers-api-openapi.yml
  format: yaml
  label: Mark Offers API
  slug: makemark-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-offers-api-openapi.yml
- filename: makemark-io-orgs-api-openapi.yml
  format: yaml
  label: Mark Orgs API
  slug: makemark-io-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-orgs-api-openapi.yml
- filename: makemark-io-proof-api-openapi.yml
  format: yaml
  label: Mark Proof API
  slug: makemark-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proof-api-openapi.yml
- filename: makemark-io-proofs-api-openapi.yml
  format: yaml
  label: Mark Proofs API
  slug: makemark-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proofs-api-openapi.yml
- filename: makemark-io-releases-api-openapi.yml
  format: yaml
  label: Mark Releases API
  slug: makemark-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-releases-api-openapi.yml
- filename: makemark-io-search-api-openapi.yml
  format: yaml
  label: Mark Search API
  slug: makemark-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-search-api-openapi.yml
- filename: makemark-io-verify-api-openapi.yml
  format: yaml
  label: Mark Verify API
  slug: makemark-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-verify-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Mark Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mark secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mark
provider_slug: makemark-io
scheme_count: 3
schemes:
- bearerFormat: pk_...
  description: An API key from POST /keys (no auth, built for agents; one free mark per network) or https://makemark.io/account (human sign-in; 3 free marks a month).
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/makemark-io-openapi.yml
  type: http
- applies_to: https://makemark.io/mcp/connect (MCP only, never REST)
  flows:
  - authorization_code + PKCE S256 (public clients only)
  name: MCP OAuth 2.1
  registration: dynamic client registration and client ID metadata documents
  scopes:
  - mark:read
  - mark:write
  - offline_access
  sources:
  - https://makemark.io/llms-full.txt
  token_lifetime: access tokens last an hour and refresh tokens rotate
  type: oauth2
- description: Keyless pay-per-mark with x402 USDC on Base; the paying wallet address becomes the creator id.
  name: x402
  sources:
  - https://makemark.io/llms-full.txt
  type: payment
slug: makemark-io-authentication
source_filename: makemark-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://makemark.io/docs\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pk_...\n  description: An API key from POST /keys (no auth, built for agents; one free mark per network) or https://makemark.io/account\n    (human sign-in; 3 free marks a month).\n  sources:\n  - openapi/makemark-io-openapi.yml\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: https://makemark.io/mcp/connect (MCP only, never REST)\n  flows:\n  - authorization_code + PKCE S256 (public clients only)\n  registration: dynamic client registration and client ID metadata documents\n  token_lifetime: access tokens last an hour and refresh tokens rotate\n  scopes:\n  - mark:read\n  - mark:write\n  - offline_access\n  sources:\n  - https://makemark.io/llms-full.txt\n- name: x402\n  type: payment\n  description: Keyless pay-per-mark with x402 USDC on Base; the paying wallet address becomes the creator\
  \ id.\n  sources:\n  - https://makemark.io/llms-full.txt\ndocs: https://makemark.io/docs\nnotes: Verification endpoints need no auth. Keys are pk_... Bearer keys, minted via POST /keys (3 per network per\n  day) or /account.\n"
source_yaml_url: https://artifacts.apis.io/makemark-io/authentication/makemark-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Content Authenticity
- Timestamping
- Digital Signature
- Provenance
- Verification
- MCP
- AI Agents
---
