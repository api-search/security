---
anonymous_access: false
api_key_in: []
api_specs:
- filename: payai-network-openapi-generated.yml
  format: yaml
  label: PayAI API
  slug: payai-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payai-network/openapi/_ae-authored/payai-network-openapi-generated.yml
auth_types: []
description: PayAI facilitator authenticates merchants using short‑lived JWTs signed with Ed25519 (EdDSA). The JWT is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PayAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PayAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PayAI
provider_slug: payai-network
scheme_count: 1
schemes:
- evidence: 'Include the JWT as a Bearer token on all facilitator requests:'
  header: Authorization
  how_to_obtain: Obtain an API key (ID and secret) via the portal‑free agent vending flow or merchant dashboard, then build and sign a JWT as described in the documentation.
  location: header
  name: PayAI JWT
  type: http-bearer
slug: payai-network-authentication
source_filename: payai-network-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.payai.network/x402/facilitators/authentication.md
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.payai.network/x402/facilitators/authentication.md\nsources:\n- https://docs.payai.network/x402/facilitators/authentication.md\n- https://docs.payai.network/x402/facilitators/agent-api-keys.md\n- https://docs.payai.network/x402/facilitators/authentication\n- https://docs.payai.network/x402/facilitators/agent-api-keys\ndescription: PayAI facilitator authenticates merchants using short‑lived JWTs signed with Ed25519 (EdDSA). The JWT is sent as a Bearer token in\n  the Authorization header.\nschemes:\n- type: http-bearer\n  name: PayAI JWT\n  evidence: 'Include the JWT as a Bearer token on all facilitator requests:'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key (ID and secret) via the portal‑free agent vending flow or merchant dashboard, then build and sign a JWT as\n    described in the documentation.\nnote: No OAuth2, apiKey, http-basic,\
  \ jwt, hmac, mtls, or other schemes are documented.\ndocs: https://docs.payai.network/x402/facilitators/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/payai-network/authentication/payai-network-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Artificial Intelligence
- Fintech
- x402
- Platform
---
