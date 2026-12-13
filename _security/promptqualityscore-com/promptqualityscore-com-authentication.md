---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: promptqualityscore-com-batch-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Batch API
  slug: promptqualityscore-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-batch-api-openapi.yml
- filename: promptqualityscore-com-compare-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Compare API
  slug: promptqualityscore-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-compare-api-openapi.yml
- filename: promptqualityscore-com-fix-injection-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Fix Injection API
  slug: promptqualityscore-com-fix-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-fix-injection-api-openapi.yml
- filename: promptqualityscore-com-free-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Free API
  slug: promptqualityscore-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-free-api-openapi.yml
- filename: promptqualityscore-com-full-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Full API
  slug: promptqualityscore-com-full-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-full-api-openapi.yml
- filename: promptqualityscore-com-grade-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Grade API
  slug: promptqualityscore-com-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-grade-api-openapi.yml
- filename: promptqualityscore-com-paid-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Paid API
  slug: promptqualityscore-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-paid-api-openapi.yml
- filename: promptqualityscore-com-preflight-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Preflight API
  slug: promptqualityscore-com-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-preflight-api-openapi.yml
- filename: promptqualityscore-com-score-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Score API
  slug: promptqualityscore-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-score-api-openapi.yml
- filename: promptqualityscore-com-variants-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Variants API
  slug: promptqualityscore-com-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-variants-api-openapi.yml
- filename: promptqualityscore-com-venice-proxy-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Venice Proxy API
  slug: promptqualityscore-com-venice-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-venice-proxy-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Prompt Quality Score Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prompt Quality Score secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Prompt Quality Score
provider_slug: promptqualityscore-com
scheme_count: 2
schemes:
- description: Bearer API key - header value is `Bearer PQS_xxx`. Obtain at https://promptqualityscore.com/api-key
  in: header
  name: bearerAuth
  parameter: Authorization
  sources:
  - openapi/promptqualityscore-com-openapi.yml
  type: apiKey
- description: x402 payment header. Clients receive a 402 challenge; pay via a wallet or x402-client and retry with X-PAYMENT.
  in: header
  name: x402
  parameter: X-PAYMENT
  sources:
  - openapi/promptqualityscore-com-openapi.yml
  type: apiKey
slug: promptqualityscore-com-authentication
source_filename: promptqualityscore-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/promptqualityscore-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Bearer API key - header value is `Bearer PQS_xxx`. Obtain at https://promptqualityscore.com/api-key\n  sources:\n  - openapi/promptqualityscore-com-openapi.yml\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 payment header. Clients receive a 402 challenge; pay via a wallet or x402-client\n    and retry with X-PAYMENT.\n  sources:\n  - openapi/promptqualityscore-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/promptqualityscore-com/authentication/promptqualityscore-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Artificial Intelligence
- Prompt Engineering
- Quality Scoring
- Software-as-a-Service
---
