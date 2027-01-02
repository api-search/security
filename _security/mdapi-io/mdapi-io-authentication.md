---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: mdapi-io-a2a-api-openapi.yml
  format: yaml
  label: mdapi.io A2a API
  slug: mdapi-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-a2a-api-openapi.yml
- filename: mdapi-io-about-api-openapi.yml
  format: yaml
  label: mdapi.io About API
  slug: mdapi-io-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-about-api-openapi.yml
- filename: mdapi-io-acp-api-openapi.yml
  format: yaml
  label: mdapi.io Acp API
  slug: mdapi-io-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-acp-api-openapi.yml
- filename: mdapi-io-health-api-openapi.yml
  format: yaml
  label: mdapi.io Health API
  slug: mdapi-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-health-api-openapi.yml
- filename: mdapi-io-llms-full-txt-api-openapi.yml
  format: yaml
  label: mdapi.io Llms Full.txt API
  slug: mdapi-io-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-llms-full-txt-api-openapi.yml
- filename: mdapi-io-llms-txt-api-openapi.yml
  format: yaml
  label: mdapi.io Llms.txt API
  slug: mdapi-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-llms-txt-api-openapi.yml
- filename: mdapi-io-mcp-api-openapi.yml
  format: yaml
  label: mdapi.io MCP API
  slug: mdapi-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-mcp-api-openapi.yml
- filename: mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api-openapi.yml
  format: yaml
  label: 'mdapi.io Mdapi.io Minimal Data API I/O: A Content Transformation Layer Primitive For AI Systems. API'
  slug: mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api-openapi.yml
- filename: mdapi-io-models-api-openapi.yml
  format: yaml
  label: mdapi.io Models API
  slug: mdapi-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-models-api-openapi.yml
- filename: mdapi-io-responses-api-openapi.yml
  format: yaml
  label: mdapi.io Responses API
  slug: mdapi-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-responses-api-openapi.yml
- filename: mdapi-io-result-api-openapi.yml
  format: yaml
  label: mdapi.io Result API
  slug: mdapi-io-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-result-api-openapi.yml
- filename: mdapi-io-token-api-openapi.yml
  format: yaml
  label: mdapi.io Token API
  slug: mdapi-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-token-api-openapi.yml
- filename: mdapi-io-well-known-api-openapi.yml
  format: yaml
  label: mdapi.io .well Known API
  slug: mdapi-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-well-known-api-openapi.yml
- filename: mdapi-io-chat-completions-api-openapi.yml
  format: yaml
  label: mdapi.io Chat Completions API
  slug: mdapi-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-chat-completions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: mdapi.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: mdapi.io secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: mdapi.io
provider_slug: mdapi-io
scheme_count: 3
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/mdapi-io-openapi.yml
  type: http
- in: header
  name: x402Payment
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/mdapi-io-openapi.yml
  type: apiKey
- in: header
  name: xPaymentLegacy
  parameter: X-PAYMENT
  sources:
  - openapi/mdapi-io-openapi.yml
  type: apiKey
slug: mdapi-io-authentication
source_filename: mdapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mdapi.io/auth.md\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/mdapi-io-openapi.yml\n- name: x402Payment\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  sources:\n  - openapi/mdapi-io-openapi.yml\n- name: xPaymentLegacy\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  sources:\n  - openapi/mdapi-io-openapi.yml\ndocs: https://mdapi.io/auth.md\nnotes:\n- There are no accounts and no sign-up. Access is a bearer token issued against a payment.\n- 'Autonomous flow: a 402 carries PAYMENT-REQUIRED; retry with PAYMENT-SIGNATURE (x402 v2) or X-PAYMENT (x402 v1); then send Authorization: Bearer <token>.'\n- 'Manual flow: the 402 carries X-MDAPI-Token-Required, X-MDAPI-Wallet-Address and X-MDAPI-QR-Payment for a human to pay.'\n- The free testing tier needs no credential.\n- POST /token rotates,\
  \ revokes or recovers a token account; the right is proven by a transaction on the paying wallet, never by the bearer alone.\n"
source_yaml_url: https://artifacts.apis.io/mdapi-io/authentication/mdapi-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Document Conversion
- Markdown
- Artificial Intelligence
- MCP
- x402
- Agents
- LLM
---
