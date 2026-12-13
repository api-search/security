---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ticktape-cc-payment-api-openapi.yml
  format: yaml
  label: TickTape Payment API
  slug: ticktape-cc-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-payment-api-openapi.yml
- filename: ticktape-cc-preflight-api-openapi.yml
  format: yaml
  label: TickTape Preflight API
  slug: ticktape-cc-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-preflight-api-openapi.yml
- filename: ticktape-cc-wallets-api-openapi.yml
  format: yaml
  label: TickTape Wallets API
  slug: ticktape-cc-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-wallets-api-openapi.yml
auth_types: []
description: Authentication schemes as published on https://ticktape.cc/auth.md
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TickTape Authentication
name_suffix: Authentication
oauth_flows: []
overview: TickTape declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TickTape
provider_slug: ticktape-cc
scheme_count: 2
schemes:
- evidence: 'Per call: retry the identical request with the `PAYMENT‑SIGNATURE` header (x402 v2) or `X-PAYMENT` header (v1) carrying the base64 payment payload'
  header: X-PAYMENT
  how_to_obtain: Purchase a per‑call x402 payment (v1) and include the base64 payment payload in the X-PAYMENT header.
  location: header
  name: X-PAYMENT
  type: apiKey
- evidence: 'Credits: send `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: 'Buy prepaid credits via `POST /api/credits` paid with USDC; response returns `{token, credits: 500}` and the token is used as a Bearer token.'
  location: header
  name: Bearer
  type: http-bearer
slug: ticktape-cc-authentication
source_filename: ticktape-cc-authentication.yml
source_heading: Authentication Profile
source_url: https://ticktape.cc/auth.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ticktape.cc/auth.md\nsources:\n- https://ticktape.cc/auth.md\ndescription: Authentication schemes as published on https://ticktape.cc/auth.md\nschemes:\n- type: apiKey\n  name: X-PAYMENT\n  evidence: 'Per call: retry the identical request with the `PAYMENT‑SIGNATURE` header (x402 v2) or `X-PAYMENT` header (v1) carrying the base64\n    payment payload'\n  location: header\n  header: X-PAYMENT\n  how_to_obtain: Purchase a per‑call x402 payment (v1) and include the base64 payment payload in the X-PAYMENT header.\n- type: http-bearer\n  name: Bearer\n  evidence: 'Credits: send `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Buy prepaid credits via `POST /api/credits` paid with USDC; response returns `{token, credits: 500}` and the token is used as\n    a Bearer token.'\ndocs: https://ticktape.cc/auth.md\nnote: 1 extracted row(s)\
  \ were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/ticktape-cc/authentication/ticktape-cc-authentication.yml
summary_line: 2 schemes
tags:
- Preflight
- Agents
- Polymarket
- USDC
- trading safety
- Cryptocurrency
---
