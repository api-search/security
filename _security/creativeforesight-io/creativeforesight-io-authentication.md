---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: creativeforesight-io-catalog-api-openapi.yml
  format: yaml
  label: Creative Foresight Catalog API
  slug: creativeforesight-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-catalog-api-openapi.yml
- filename: creativeforesight-io-diagnostics-api-openapi.yml
  format: yaml
  label: Creative Foresight Diagnostics API
  slug: creativeforesight-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-diagnostics-api-openapi.yml
- filename: creativeforesight-io-flows-api-openapi.yml
  format: yaml
  label: Creative Foresight Flows API
  slug: creativeforesight-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-flows-api-openapi.yml
- filename: creativeforesight-io-insights-api-openapi.yml
  format: yaml
  label: Creative Foresight Insights API
  slug: creativeforesight-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-insights-api-openapi.yml
- filename: creativeforesight-io-keys-api-openapi.yml
  format: yaml
  label: Creative Foresight Keys API
  slug: creativeforesight-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-keys-api-openapi.yml
- filename: creativeforesight-io-observations-api-openapi.yml
  format: yaml
  label: Creative Foresight Observations API
  slug: creativeforesight-io-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-observations-api-openapi.yml
- filename: creativeforesight-io-signals-api-openapi.yml
  format: yaml
  label: Creative Foresight Signals API
  slug: creativeforesight-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signals-api-openapi.yml
- filename: creativeforesight-io-signing-api-openapi.yml
  format: yaml
  label: Creative Foresight Signing API
  slug: creativeforesight-io-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signing-api-openapi.yml
- filename: creativeforesight-io-signup-api-openapi.yml
  format: yaml
  label: Creative Foresight Signup API
  slug: creativeforesight-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeforesight-io/openapi/creativeforesight-io-signup-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Creative Foresight Authentication
name_suffix: Authentication
oauth_flows: []
overview: Creative Foresight secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Creative Foresight
provider_slug: creativeforesight-io
scheme_count: 4
schemes:
- bearerFormat: cf_live_ or cf_test_ API key
  description: 'Foresight API key sent as an Authorization: Bearer header.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/creativeforesight-io-openapi.yml
  type: http
- description: Foresight API key sent as an X-API-Key header.
  in: header
  name: X-API-Key
  parameter: X-API-Key
  sources:
  - openapi/creativeforesight-io-openapi.yml
  type: apiKey
- bearerFormat: sat_ envelope access token
  description: The accessToken POST /v1/sign returned for this envelope (shown once).
  name: envelopeAccessToken
  scheme: bearer
  sources:
  - openapi/creativeforesight-io-openapi.yml
  type: http
- description: 'Anonymous pay-per-request: answer HTTP 402 with a signed USDC (Base mainnet) payload in the PAYMENT-SIGNATURE header; no account required.'
  name: x402
  sources:
  - https://docs.creativeforesight.io/guides/paying
  type: payment
slug: creativeforesight-io-authentication
source_filename: creativeforesight-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/creativeforesight-io-openapi.yml\n- https://docs.creativeforesight.io/guides/pricing\n- https://docs.creativeforesight.io/guides/signing\n- https://docs.creativeforesight.io/guides/paying\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: cf_live_ or cf_test_ API key\n  description: 'Foresight API key sent as an Authorization: Bearer header.'\n  sources:\n  - openapi/creativeforesight-io-openapi.yml\n- name: X-API-Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Foresight API key sent as an X-API-Key header.\n  sources:\n  - openapi/creativeforesight-io-openapi.yml\n- name: envelopeAccessToken\n  type: http\n  scheme: bearer\n  bearerFormat: sat_ envelope access token\n  description: The accessToken POST /v1/sign returned for this envelope (shown once).\n  sources:\n  - openapi/creativeforesight-io-openapi.yml\n\
  - name: x402\n  type: payment\n  description: 'Anonymous pay-per-request: answer HTTP 402 with a signed USDC (Base mainnet) payload in the PAYMENT-SIGNATURE header; no account required.'\n  sources:\n  - https://docs.creativeforesight.io/guides/paying\ndocs: https://docs.creativeforesight.io/guides/keys\nkey_lifecycle:\n  issue: POST /v1/signup (free key returned once)\n  rotate: POST /v1/keys/rotate\n  revoke: POST /v1/keys/revoke\n  recover: POST /v1/keys/recover + /v1/keys/recover/confirm (paid keys)\n"
source_yaml_url: https://artifacts.apis.io/creativeforesight-io/authentication/creativeforesight-io-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Economic Data
- Time Series
- Statistics
- Financial Data
- MCP
- x402
- Agents
- E-Signature
---
