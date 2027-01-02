---
anonymous_access: false
api_key_in: []
api_specs:
- filename: probeline-io-icd10-api-openapi.yml
  format: yaml
  label: ProbeLine Icd10 API
  slug: probeline-io-icd10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-icd10-api-openapi.yml
- filename: probeline-io-implants-api-openapi.yml
  format: yaml
  label: ProbeLine Implants API
  slug: probeline-io-implants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-implants-api-openapi.yml
- filename: probeline-io-perio-api-openapi.yml
  format: yaml
  label: ProbeLine Perio API
  slug: probeline-io-perio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-perio-api-openapi.yml
- filename: probeline-io-reference-api-openapi.yml
  format: yaml
  label: ProbeLine Reference API
  slug: probeline-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-reference-api-openapi.yml
- filename: probeline-io-version-api-openapi.yml
  format: yaml
  label: ProbeLine Version API
  slug: probeline-io-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-version-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ProbeLine Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProbeLine declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ProbeLine
provider_slug: probeline-io
scheme_count: 2
schemes:
- challenge_header: PAYMENT-REQUIRED
  challenge_status: 402
  description: No account and no API key. A paid route without payment returns HTTP 402 with a PAYMENT-REQUIRED header; sign the payment and retry with PAYMENT-SIGNATURE. x402 v2, scheme "exact", network eip155:8453 (Base mainnet), asset USDC.
  discovery: https://probeline.io/.well-known/x402
  kind: payment
  request_header: PAYMENT-SIGNATURE
  type: x402
- description: 'Invited-team trial token granting free paid calls up to a quota; also accepted as Authorization: Bearer <token>. Responses carry X-ProbeLine-Trial-Remaining. Request one from ryan@probeline.io.'
  in: header
  name: X-ProbeLine-Trial
  optional: true
  type: apiKey
slug: probeline-io-authentication
source_filename: probeline-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://probeline.io/llms.txt\ndocs: https://probeline.io/docs\nname: ProbeLine authentication\nschemes:\n- type: x402\n  kind: payment\n  description: No account and no API key. A paid route without payment returns HTTP 402 with a PAYMENT-REQUIRED header; sign\n    the payment and retry with PAYMENT-SIGNATURE. x402 v2, scheme \"exact\", network eip155:8453 (Base mainnet), asset USDC.\n  request_header: PAYMENT-SIGNATURE\n  challenge_header: PAYMENT-REQUIRED\n  challenge_status: 402\n  discovery: https://probeline.io/.well-known/x402\n- type: apiKey\n  in: header\n  name: X-ProbeLine-Trial\n  description: 'Invited-team trial token granting free paid calls up to a quota; also accepted as Authorization: Bearer <token>.\n    Responses carry X-ProbeLine-Trial-Remaining. Request one from ryan@probeline.io.'\n  optional: true\nanonymous:\n- GET /v1/implants\n- GET /v1/reference/implant-complications\n- GET /v1/version\n- MCP tools\
  \ search_implants and implant_complications_reference\nnote: The OpenAPI declares no securitySchemes; payment is negotiated per request through x402 rather than authenticated.\n"
source_yaml_url: https://artifacts.apis.io/probeline-io/authentication/probeline-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Dental
- Healthcare
- Clinical Decision Support
- ICD-10-CM
- x402
- MCP
- Agent-Native
- Medical Devices
---
