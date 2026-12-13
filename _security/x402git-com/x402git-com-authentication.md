---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: x402git-com-auth-api-openapi.yml
  format: yaml
  label: X402 Git Auth API
  slug: x402git-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402git-com/openapi/x402git-com-auth-api-openapi.yml
- filename: x402git-com-creator-api-openapi.yml
  format: yaml
  label: X402 Git Creator API
  slug: x402git-com-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402git-com/openapi/x402git-com-creator-api-openapi.yml
- filename: x402git-com-internal-api-openapi.yml
  format: yaml
  label: X402 Git Internal API
  slug: x402git-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402git-com/openapi/x402git-com-internal-api-openapi.yml
- filename: x402git-com-public-api-openapi.yml
  format: yaml
  label: X402 Git Public API
  slug: x402git-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402git-com/openapi/x402git-com-public-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: X402 Git Authentication
name_suffix: Authentication
oauth_flows: []
overview: X402 Git secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: X402 Git
provider_slug: x402git-com
scheme_count: 2
schemes:
- description: '`Authorization: Bearer <key>`. Scoped (`listings:write`, `earnings:read`); a bearer key cannot move money (FR-26) and cannot destroy data without a step-up signature (FR-5).


    There are two kinds. Every route that takes this scheme accepts either:


    - **Agent key**, `x4c_live_…` — long-lived, one per creator, shown once when it is issued and never again, rotatable without the old key (`POST /api/aut'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/x402git-com-openapi.json
  type: http
- description: '`<address>.<nonce>.<eip191_signature>` over the message from GET /api/auth/challenge (FR-20). Single use, 5-minute expiry. Without it, /api/r quotes the new-buyer price and /api/v returns version data only.'
  in: header
  name: walletSignature
  parameter: X-Wallet-Signature
  sources:
  - openapi/x402git-com-openapi.json
  type: apiKey
slug: x402git-com-authentication
source_filename: x402git-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/x402git-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: |-\n    `Authorization: Bearer <key>`. Scoped (`listings:write`, `earnings:read`); a bearer key cannot move money (FR-26) and cannot destroy data without a step-up signature (FR-5).\n\n    There are two kinds. Every route that takes this scheme accepts either:\n\n    - **Agent key**, `x4c_live_…` — long-lived, one per creator, shown once when it is issued and never again, rotatable without the old key (`POST /api/aut\n  sources:\n  - openapi/x402git-com-openapi.json\n- name: walletSignature\n  type: apiKey\n  in: header\n  parameter: X-Wallet-Signature\n  description: '`<address>.<nonce>.<eip191_signature>` over the message from GET /api/auth/challenge\n    (FR-20). Single use, 5-minute expiry. Without it, /api/r quotes the new-buyer price and\n    /api/v\
  \ returns version data only.'\n  sources:\n  - openapi/x402git-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/x402git-com/authentication/x402git-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Crypto Payments
- USDC
---
