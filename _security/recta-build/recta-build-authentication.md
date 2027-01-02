---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: recta-build-golden-corridor-api-openapi.yml
  format: yaml
  label: Recta Golden Corridor API
  slug: recta-build-golden-corridor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-golden-corridor-api-openapi.yml
- filename: recta-build-preflight-api-openapi.yml
  format: yaml
  label: Recta Preflight API
  slug: recta-build-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-preflight-api-openapi.yml
- filename: recta-build-status-api-openapi.yml
  format: yaml
  label: Recta Status API
  slug: recta-build-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-status-api-openapi.yml
- filename: recta-build-x402-api-openapi.yml
  format: yaml
  label: Recta X402 API
  slug: recta-build-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Recta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recta secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Recta
provider_slug: recta-build
scheme_count: 3
schemes:
- description: The agent's EVM sender address (not a secret).
  in: header
  name: rectaSigner
  parameter: x-recta-signer
  sources:
  - openapi/recta-build-openapi.yml
  type: apiKey
- description: Unix seconds of the signature.
  in: header
  name: rectaIssuedAt
  parameter: x-recta-issued-at
  sources:
  - openapi/recta-build-openapi.yml
  type: apiKey
- description: EIP-191 signature of the "Recta signed request v1" message (see info.description).
  in: header
  name: rectaSignature
  parameter: x-recta-signature
  sources:
  - openapi/recta-build-openapi.yml
  type: apiKey
slug: recta-build-authentication
source_filename: recta-build-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api.recta.build/llms.txt ; openapi/recta-build-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: rectaSigner\n  type: apiKey\n  in: header\n  parameter: x-recta-signer\n  description: The agent's EVM sender address (not a secret).\n  sources:\n  - openapi/recta-build-openapi.yml\n- name: rectaIssuedAt\n  type: apiKey\n  in: header\n  parameter: x-recta-issued-at\n  description: Unix seconds of the signature.\n  sources:\n  - openapi/recta-build-openapi.yml\n- name: rectaSignature\n  type: apiKey\n  in: header\n  parameter: x-recta-signature\n  description: EIP-191 signature of the \"Recta signed request v1\" message (see info.description).\n  sources:\n  - openapi/recta-build-openapi.yml\ndocs: https://api.recta.build/llms.txt\nnote: 'The three apiKey-typed headers together carry an EIP-191 wallet signature (not a secret key). Alternatives documented: SIGN-IN-WITH-X (EIP-4361)\
  \ header, smart-account signatures (ERC-1271/ERC-6492, x-recta-signer-chain: 8453), and unsigned x402 upto payment on /v1/x402/route. No API key, account or secret is issued.'\n"
source_yaml_url: https://artifacts.apis.io/recta-build/authentication/recta-build-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Blockchain
- Cross-Chain
- Stablecoins
- Bridge
- AI Agents
- MCP
- x402
- Payments
---
