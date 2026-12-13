---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: roundhouseai-io-account-api-openapi.yml
  format: yaml
  label: Roundhouse Account API
  slug: roundhouseai-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-account-api-openapi.yml
- filename: roundhouseai-io-capabilities-api-openapi.yml
  format: yaml
  label: Roundhouse Capabilities API
  slug: roundhouseai-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-capabilities-api-openapi.yml
- filename: roundhouseai-io-discovery-api-openapi.yml
  format: yaml
  label: Roundhouse Discovery API
  slug: roundhouseai-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-discovery-api-openapi.yml
- filename: roundhouseai-io-entities-api-openapi.yml
  format: yaml
  label: Roundhouse Entities API
  slug: roundhouseai-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-entities-api-openapi.yml
- filename: roundhouseai-io-kya-api-openapi.yml
  format: yaml
  label: Roundhouse KYA API
  slug: roundhouseai-io-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-kya-api-openapi.yml
- filename: roundhouseai-io-mcp-api-openapi.yml
  format: yaml
  label: Roundhouse MCP API
  slug: roundhouseai-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-mcp-api-openapi.yml
- filename: roundhouseai-io-settlements-api-openapi.yml
  format: yaml
  label: Roundhouse Settlements API
  slug: roundhouseai-io-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-settlements-api-openapi.yml
- filename: roundhouseai-io-sql-api-openapi.yml
  format: yaml
  label: Roundhouse SQL API
  slug: roundhouseai-io-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-sql-api-openapi.yml
- filename: roundhouseai-io-telemetry-api-openapi.yml
  format: yaml
  label: Roundhouse Telemetry API
  slug: roundhouseai-io-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-telemetry-api-openapi.yml
- filename: roundhouseai-io-x402-api-openapi.yml
  format: yaml
  label: Roundhouse X402 API
  slug: roundhouseai-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Roundhouse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roundhouse secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Roundhouse
provider_slug: roundhouseai-io
scheme_count: 2
schemes:
- description: An `rh_live_…` key as a bearer token. Optional — raises rate limits.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/roundhouseai-io-openapi.json
  type: http
- description: The same key, as a header. Equivalent to the bearer form.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/roundhouseai-io-openapi.json
  type: apiKey
slug: roundhouseai-io-authentication
source_filename: roundhouseai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/roundhouseai-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An `rh_live_…` key as a bearer token. Optional — raises rate limits.\n  sources:\n  - openapi/roundhouseai-io-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same key, as a header. Equivalent to the bearer form.\n  sources:\n  - openapi/roundhouseai-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/roundhouseai-io/authentication/roundhouseai-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Agentic Payments
- On-chain Identity
- TrustLayer
- Analytics
---
