---
anonymous_access: false
api_key_in: []
api_specs:
- filename: buysense-online-products-api-openapi.yml
  format: yaml
  label: BuySense Products API
  slug: buysense-online-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-products-api-openapi.yml
- filename: buysense-online-quotes-api-openapi.yml
  format: yaml
  label: BuySense Quotes API
  slug: buysense-online-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-quotes-api-openapi.yml
- filename: buysense-online-rfqs-api-openapi.yml
  format: yaml
  label: BuySense Rfqs API
  slug: buysense-online-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-rfqs-api-openapi.yml
- filename: buysense-online-usage-api-openapi.yml
  format: yaml
  label: BuySense Usage API
  slug: buysense-online-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-usage-api-openapi.yml
- filename: buysense-online-watches-api-openapi.yml
  format: yaml
  label: BuySense Watches API
  slug: buysense-online-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-watches-api-openapi.yml
auth_types: []
description: BuySense uses API keys for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BuySense Authentication
name_suffix: Authentication
oauth_flows: []
overview: BuySense declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BuySense
provider_slug: buysense-online
scheme_count: 1
schemes:
- evidence: 'API keys Keys for the BuySense API and MCP server. Keep them secret: anyone with a key can use your quota.'
  type: apiKey
slug: buysense-online-authentication
source_filename: buysense-online-authentication.yml
source_heading: Authentication Profile
source_url: https://buysense.online/developers/keys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://buysense.online/developers/keys\nsources:\n- https://buysense.online/developers/keys\n- https://buysense.online/tools/home-office-planner\ndescription: BuySense uses API keys for authentication.\nschemes:\n- type: apiKey\n  evidence: 'API keys Keys for the BuySense API and MCP server. Keep them secret: anyone with a key can use your quota.'\nnote: The documentation does not specify where the API key should be sent (header, query, or body) or the header name.\ndocs: https://buysense.online/developers/keys\n"
source_yaml_url: https://artifacts.apis.io/buysense-online/authentication/buysense-online-authentication.yml
summary_line: 1 scheme
tags:
- Product Search
- Price Comparison
- Quotation Analysis
- AI Agents
---
