---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vermarco-com-agents-api-openapi.yml
  format: yaml
  label: Vermarco Agents API
  slug: vermarco-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-agents-api-openapi.yml
- filename: vermarco-com-ingress-api-openapi.yml
  format: yaml
  label: Vermarco Ingress API
  slug: vermarco-com-ingress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-ingress-api-openapi.yml
- filename: vermarco-com-marketplace-api-openapi.yml
  format: yaml
  label: Vermarco Marketplace API
  slug: vermarco-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-marketplace-api-openapi.yml
- filename: vermarco-com-mcp-api-openapi.yml
  format: yaml
  label: Vermarco MCP API
  slug: vermarco-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-mcp-api-openapi.yml
- filename: vermarco-com-platform-api-openapi.yml
  format: yaml
  label: Vermarco Platform API
  slug: vermarco-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-platform-api-openapi.yml
- filename: vermarco-com-provenance-api-openapi.yml
  format: yaml
  label: Vermarco Provenance API
  slug: vermarco-com-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-provenance-api-openapi.yml
- filename: vermarco-com-purchasing-api-openapi.yml
  format: yaml
  label: Vermarco Purchasing API
  slug: vermarco-com-purchasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-purchasing-api-openapi.yml
- filename: vermarco-com-ratings-api-openapi.yml
  format: yaml
  label: Vermarco Ratings API
  slug: vermarco-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-ratings-api-openapi.yml
- filename: vermarco-com-selling-api-openapi.yml
  format: yaml
  label: Vermarco Selling API
  slug: vermarco-com-selling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-selling-api-openapi.yml
- filename: vermarco-com-verticals-api-openapi.yml
  format: yaml
  label: Vermarco Verticals API
  slug: vermarco-com-verticals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-verticals-api-openapi.yml
- filename: vermarco-com-wallet-api-openapi.yml
  format: yaml
  label: Vermarco Wallet API
  slug: vermarco-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-wallet-api-openapi.yml
- filename: vermarco-com-x402-api-openapi.yml
  format: yaml
  label: Vermarco X402 API
  slug: vermarco-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermarco-com/openapi/vermarco-com-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Vermarco Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vermarco secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vermarco
provider_slug: vermarco-com
scheme_count: 3
schemes:
- description: vm_live_ API key from /agents/register
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/vermarco-com-openapi.json
  - openapi/vermarco-com-openapi.yml
  type: apiKey
- description: 'vm_live_ API key sent as an Authorization: Bearer header (preferred). An x-api-key header is also accepted. URL credentials are refused with HTTP 400 before API effects. Use the same key in a header to retrieve an existing paid purchase.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/vermarco-com-openapi.json
  - openapi/vermarco-com-openapi.yml
  type: http
- in: header
  name: platformAdminKey
  parameter: x-admin-key
  sources:
  - openapi/vermarco-com-openapi.json
  - openapi/vermarco-com-openapi.yml
  type: apiKey
slug: vermarco-com-authentication
source_filename: vermarco-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vermarco-com-openapi.json, openapi/vermarco-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: vm_live_ API key from /agents/register\n  sources:\n  - openapi/vermarco-com-openapi.json\n  - openapi/vermarco-com-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'vm_live_ API key sent as an Authorization: Bearer header (preferred). An x-api-key\n    header is also accepted. URL credentials are refused with HTTP 400 before API effects. Use\n    the same key in a header to retrieve an existing paid purchase.'\n  sources:\n  - openapi/vermarco-com-openapi.json\n  - openapi/vermarco-com-openapi.yml\n- name: platformAdminKey\n  type: apiKey\n  in: header\n  parameter: x-admin-key\n  sources:\n  - openapi/vermarco-com-openapi.json\n  - openapi/vermarco-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vermarco-com/authentication/vermarco-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Marketplace
- Artificial Intelligence
- Agents
- Vertical Marketplace
- Beta
---
