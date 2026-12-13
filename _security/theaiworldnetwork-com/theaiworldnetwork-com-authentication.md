---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: theaiworldnetwork-com-accounts-api-openapi.yml
  format: yaml
  label: AI Fusion One Accounts API
  slug: theaiworldnetwork-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-accounts-api-openapi.yml
- filename: theaiworldnetwork-com-data-api-openapi.yml
  format: yaml
  label: AI Fusion One Data API
  slug: theaiworldnetwork-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-data-api-openapi.yml
- filename: theaiworldnetwork-com-discovery-api-openapi.yml
  format: yaml
  label: AI Fusion One Discovery API
  slug: theaiworldnetwork-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-discovery-api-openapi.yml
- filename: theaiworldnetwork-com-intelligence-api-openapi.yml
  format: yaml
  label: AI Fusion One Intelligence API
  slug: theaiworldnetwork-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-intelligence-api-openapi.yml
- filename: theaiworldnetwork-com-mcp-api-openapi.yml
  format: yaml
  label: AI Fusion One MCP API
  slug: theaiworldnetwork-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-mcp-api-openapi.yml
- filename: theaiworldnetwork-com-monitoring-api-openapi.yml
  format: yaml
  label: AI Fusion One Monitoring API
  slug: theaiworldnetwork-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-monitoring-api-openapi.yml
- filename: theaiworldnetwork-com-partners-api-openapi.yml
  format: yaml
  label: AI Fusion One Partners API
  slug: theaiworldnetwork-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-partners-api-openapi.yml
- filename: theaiworldnetwork-com-receipts-api-openapi.yml
  format: yaml
  label: AI Fusion One Receipts API
  slug: theaiworldnetwork-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theaiworldnetwork-com/openapi/theaiworldnetwork-com-receipts-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: AI Fusion One Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Fusion One secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AI Fusion One
provider_slug: theaiworldnetwork-com
scheme_count: 2
schemes:
- description: Receipt token returned when a transaction is created.
  name: receiptToken
  scheme: bearer
  sources:
  - openapi/theaiworldnetwork-com-openapi.json
  type: http
- description: 'x402 v1 payment payload (base64 JSON; scheme exact, network base, USDC 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913). Optional: omit it to receive the 402 challenge with exact requirements, or send trial:true in the body for a free trial call.'
  in: header
  name: x402
  parameter: X-PAYMENT
  sources:
  - openapi/theaiworldnetwork-com-openapi.json
  type: apiKey
slug: theaiworldnetwork-com-authentication
source_filename: theaiworldnetwork-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/theaiworldnetwork-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: receiptToken\n  type: http\n  scheme: bearer\n  description: Receipt token returned when a transaction is created.\n  sources:\n  - openapi/theaiworldnetwork-com-openapi.json\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: 'x402 v1 payment payload (base64 JSON; scheme exact, network base, USDC 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913).\n    Optional: omit it to receive the 402 challenge with exact requirements, or send trial:true\n    in the body for a free trial call.'\n  sources:\n  - openapi/theaiworldnetwork-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/theaiworldnetwork-com/authentication/theaiworldnetwork-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Payments
- USDC
- Base
- MCP
---
