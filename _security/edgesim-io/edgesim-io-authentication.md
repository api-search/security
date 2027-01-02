---
anonymous_access: true
api_key_in: []
api_specs:
- filename: edgesim-io-acp-api-openapi.yml
  format: yaml
  label: EDGeSIM Acp API
  slug: edgesim-io-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-acp-api-openapi.yml
- filename: edgesim-io-coverage-api-openapi.yml
  format: yaml
  label: EDGeSIM Coverage API
  slug: edgesim-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-coverage-api-openapi.yml
- filename: edgesim-io-mcp-api-openapi.yml
  format: yaml
  label: EDGeSIM MCP API
  slug: edgesim-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-mcp-api-openapi.yml
- filename: edgesim-io-order-api-openapi.yml
  format: yaml
  label: EDGeSIM Order API
  slug: edgesim-io-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-order-api-openapi.yml
- filename: edgesim-io-products-api-openapi.yml
  format: yaml
  label: EDGeSIM Products API
  slug: edgesim-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-products-api-openapi.yml
- filename: edgesim-io-quote-api-openapi.yml
  format: yaml
  label: EDGeSIM Quote API
  slug: edgesim-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-quote-api-openapi.yml
- filename: edgesim-io-refund-api-openapi.yml
  format: yaml
  label: EDGeSIM Refund API
  slug: edgesim-io-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-refund-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EDGeSIM Authentication
name_suffix: Authentication
oauth_flows: []
overview: EDGeSIM declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: EDGeSIM
provider_slug: edgesim-io
scheme_count: 2
schemes:
- description: The OpenAPI declares no securitySchemes; catalog, coverage, quote, order-lookup (email + order_id) and refund operations are called anonymously.
  name: public
  type: none
- description: Authorized B2B partner key debiting a pre-funded partner wallet; issuance is not documented publicly.
  in: body
  name: b2b_api_key
  parameter: b2b_api_key
  scope: create_esim_order MCP tool only
  type: apiKey
slug: edgesim-io-authentication
source_filename: edgesim-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://edgesim.io/openapi.yaml\n- https://edgesim.io/mcp\nschemes:\n- name: public\n  type: none\n  description: The OpenAPI declares no securitySchemes; catalog, coverage, quote, order-lookup (email + order_id)\n    and refund operations are called anonymously.\n- name: b2b_api_key\n  type: apiKey\n  in: body\n  parameter: b2b_api_key\n  scope: create_esim_order MCP tool only\n  description: Authorized B2B partner key debiting a pre-funded partner wallet; issuance is not documented publicly.\ndocs: https://edgesim.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/edgesim-io/authentication/edgesim-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- eSIM
- Travel
- Telecommunications
- Mobile Data
- E-Commerce
- MCP
- Agentic Commerce
---
