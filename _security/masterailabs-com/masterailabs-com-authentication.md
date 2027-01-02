---
anonymous_access: false
api_key_in: []
api_specs:
- filename: masterailabs-com-agents-json-api-openapi.yml
  format: yaml
  label: Master AI Labs Agents.json API
  slug: masterailabs-com-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-agents-json-api-openapi.yml
- filename: masterailabs-com-mcp-api-openapi.yml
  format: yaml
  label: Master AI Labs MCP API
  slug: masterailabs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-mcp-api-openapi.yml
- filename: masterailabs-com-paid-tools-api-openapi.yml
  format: yaml
  label: Master AI Labs paid tools API
  slug: masterailabs-com-paid-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-paid-tools-api-openapi.yml
- filename: masterailabs-com-store-api-openapi.yml
  format: yaml
  label: Master AI Labs Store API
  slug: masterailabs-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-store-api-openapi.yml
- filename: masterailabs-com-x402-api-openapi.yml
  format: yaml
  label: Master AI Labs X402 API
  slug: masterailabs-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterailabs-com/openapi/masterailabs-com-x402-api-openapi.yml
auth_types: []
description: Authentication for Master AI Labs MCP store
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Master AI Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Master AI Labs declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Master AI Labs
provider_slug: masterailabs-com
scheme_count: 3
schemes:
- evidence: 'Over plain HTTP: POST /api/store/credits/open , then Authorization: Bearer with the store key;'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Authorization: Bearer <api_key>  (or X-Store-Key header, or api_key in the JSON body / MCP arguments)'
  header: X-Store-Key
  location: header
  name: X-Store-Key
  source: https://masterailabs.com/agents.json
  type: apiKey
- evidence: Without a PAYMENT-SIGNATURE header you get 402 with the x402 offer; you are charged only when the tool succeeds.
  header: PAYMENT-SIGNATURE
  location: header
  name: x402 payment
  note: payment-as-authorization for pay-per-call tools; not declared as an OpenAPI securityScheme
  source: https://masterailabs.com/.well-known/store-openapi.json
  type: x402
slug: masterailabs-com-authentication
source_filename: masterailabs-com-authentication.yml
source_heading: Authentication Profile
source_url: https://masterailabs.com/mcp
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://masterailabs.com/mcp\nsources:\n- https://masterailabs.com/mcp\n- https://masterailabs.com/agents.json\n- https://masterailabs.com/openapi.json\ndescription: Authentication for Master AI Labs MCP store\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Over plain HTTP: POST /api/store/credits/open , then Authorization: Bearer with the store key;'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-Store-Key\n  location: header\n  header: X-Store-Key\n  evidence: 'Authorization: Bearer <api_key>  (or X-Store-Key header, or api_key in the JSON body / MCP arguments)'\n  source: https://masterailabs.com/agents.json\n- type: x402\n  name: x402 payment\n  location: header\n  header: PAYMENT-SIGNATURE\n  evidence: Without a PAYMENT-SIGNATURE header you get 402 with the x402 offer; you are charged only when the tool succeeds.\n  source: https://masterailabs.com/.well-known/store-openapi.json\n\
  \  note: payment-as-authorization for pay-per-call tools; not declared as an OpenAPI securityScheme\nnote: 'Sign-in: none. No API key, no account.'\ndocs: https://masterailabs.com/mcp\nunauthenticated: Discovery (agents.json, prices, tool catalog), ordering, messages and the MCP server need no sign-in.\n"
source_yaml_url: https://artifacts.apis.io/masterailabs-com/authentication/masterailabs-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Agentic Commerce
- x402
- MCP
- Payments
- USDC
- Small Business
- Automation
- A2A
---
