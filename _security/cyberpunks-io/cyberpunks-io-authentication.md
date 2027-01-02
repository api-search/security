---
anonymous_access: true
api_key_in: []
api_specs:
- filename: cyberpunks-io-about-api-openapi.yml
  format: yaml
  label: cyberpunks.io About API
  slug: cyberpunks-io-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-about-api-openapi.yml
- filename: cyberpunks-io-catalog-api-openapi.yml
  format: yaml
  label: cyberpunks.io Catalog API
  slug: cyberpunks-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-catalog-api-openapi.yml
- filename: cyberpunks-io-find-api-openapi.yml
  format: yaml
  label: cyberpunks.io Find API
  slug: cyberpunks-io-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-find-api-openapi.yml
- filename: cyberpunks-io-mcp-api-openapi.yml
  format: yaml
  label: cyberpunks.io MCP API
  slug: cyberpunks-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-mcp-api-openapi.yml
- filename: cyberpunks-io-privacy-api-openapi.yml
  format: yaml
  label: cyberpunks.io Privacy API
  slug: cyberpunks-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-privacy-api-openapi.yml
- filename: cyberpunks-io-requests-api-openapi.yml
  format: yaml
  label: cyberpunks.io Requests API
  slug: cyberpunks-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-requests-api-openapi.yml
- filename: cyberpunks-io-resolve-api-openapi.yml
  format: yaml
  label: cyberpunks.io Resolve API
  slug: cyberpunks-io-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-resolve-api-openapi.yml
- filename: cyberpunks-io-terms-api-openapi.yml
  format: yaml
  label: cyberpunks.io Terms API
  slug: cyberpunks-io-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberpunks-io/openapi/cyberpunks-io-terms-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: cyberpunks.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: cyberpunks.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: cyberpunks.io
provider_slug: cyberpunks-io
scheme_count: 2
schemes:
- description: No account, no API key, no human sign-up.
  name: anonymous
  type: none
- description: 'Paid operation (resolve): unpaid call returns HTTP 402 with a PAYMENT-REQUIRED header (x402 v2); pay in USDC on Base (eip155:8453) or Polygon (eip155:137) with any x402 client and retry.'
  name: x402 payment
  operations:
  - resolve
  type: x402
slug: cyberpunks-io-authentication
source_filename: cyberpunks-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: cyberpunks.io authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://cyberpunks.io/llms.txt\nschemes:\n- type: none\n  name: anonymous\n  description: No account, no API key, no human sign-up.\n- type: x402\n  name: x402 payment\n  description: 'Paid operation (resolve): unpaid call returns HTTP 402 with a PAYMENT-REQUIRED header (x402 v2); pay in USDC on Base (eip155:8453) or Polygon (eip155:137) with any x402 client and retry.'\n  operations:\n  - resolve\ndocs: https://cyberpunks.io/llms.txt\nnote: The OpenAPI declares no securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/cyberpunks-io/authentication/cyberpunks-io-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Service Point
- Machine-Readable
---
