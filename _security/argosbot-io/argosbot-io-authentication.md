---
anonymous_access: false
api_key_in: []
api_specs:
- filename: argosbot-io-a2a-api-openapi.yml
  format: yaml
  label: Argos Bot A2a API
  slug: argosbot-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-a2a-api-openapi.yml
- filename: argosbot-io-authorization-api-openapi.yml
  format: yaml
  label: Argos Bot Authorization API
  slug: argosbot-io-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-authorization-api-openapi.yml
- filename: argosbot-io-blockchain-data-api-openapi.yml
  format: yaml
  label: Argos Bot Blockchain data API
  slug: argosbot-io-blockchain-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-blockchain-data-api-openapi.yml
- filename: argosbot-io-jobs-api-openapi.yml
  format: yaml
  label: Argos Bot Jobs API
  slug: argosbot-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-jobs-api-openapi.yml
- filename: argosbot-io-lookup-api-openapi.yml
  format: yaml
  label: Argos Bot Lookup API
  slug: argosbot-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-lookup-api-openapi.yml
- filename: argosbot-io-well-known-api-openapi.yml
  format: yaml
  label: Argos Bot .well Known API
  slug: argosbot-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-well-known-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Argos Bot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Argos Bot secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Argos Bot
provider_slug: argosbot-io
scheme_count: 1
schemes:
- description: Capability issued only for a paid job; independent of wallet signing
  name: JobAccess
  scheme: bearer
  sources:
  - openapi/argosbot-io-cts-bridge-api-openapi.yml
  type: http
slug: argosbot-io-authentication
source_filename: argosbot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/argosbot-io-cts-bridge-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: JobAccess\n  type: http\n  scheme: bearer\n  description: Capability issued only for a paid job; independent of wallet signing\n  sources:\n  - openapi/argosbot-io-cts-bridge-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/argosbot-io/authentication/argosbot-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Blockchain
- Cryptocurrency
- Bridge
- Stablecoins
- x402
- MCP
- A2A
- Agentic Payments
---
