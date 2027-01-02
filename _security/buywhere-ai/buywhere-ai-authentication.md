---
anonymous_access: false
api_key_in: []
api_specs:
- filename: buywhere-ai-auth-api-openapi.yml
  format: yaml
  label: BuyWhere Auth API
  slug: buywhere-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-auth-api-openapi.yml
- filename: buywhere-ai-categories-api-openapi.yml
  format: yaml
  label: BuyWhere Categories API
  slug: buywhere-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-categories-api-openapi.yml
- filename: buywhere-ai-featured-api-openapi.yml
  format: yaml
  label: BuyWhere Featured API
  slug: buywhere-ai-featured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-featured-api-openapi.yml
- filename: buywhere-ai-products-api-openapi.yml
  format: yaml
  label: BuyWhere Products API
  slug: buywhere-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-products-api-openapi.yml
- filename: buywhere-ai-usage-api-openapi.yml
  format: yaml
  label: BuyWhere Usage API
  slug: buywhere-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-usage-api-openapi.yml
auth_types: []
description: Authentication methods for BuyWhere MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BuyWhere Authentication
name_suffix: Authentication
oauth_flows: []
overview: BuyWhere declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BuyWhere
provider_slug: buywhere-ai
scheme_count: 1
schemes:
- evidence: 'Include your API key in the Authorization header with the Bearer prefix:'
  header: Authorization
  how_to_obtain: Call POST https://api.buywhere.ai/v1/auth/register?verify=false with a JSON body {"agent_name":"my-agent"} to receive an api_key.
  location: header
  name: API Key Bearer
  type: http-bearer
slug: buywhere-ai-authentication
source_filename: buywhere-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://buywhere.ai/api-keys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://buywhere.ai/api-keys\nsources:\n- https://buywhere.ai/api-keys\n- https://buywhere.ai/docs/authentication\n- https://buywhere.ai/quickstart#main-content\n- https://buywhere.ai/quickstart#main-navigation\ndescription: Authentication methods for BuyWhere MCP\nschemes:\n- type: http-bearer\n  name: API Key Bearer\n  evidence: 'Include your API key in the Authorization header with the Bearer prefix:'\n  location: header\n  header: Authorization\n  how_to_obtain: Call POST https://api.buywhere.ai/v1/auth/register?verify=false with a JSON body {\"agent_name\":\"my-agent\"} to receive an api_key.\ndocs: https://buywhere.ai/api-keys\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/buywhere-ai/authentication/buywhere-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Product Catalog
- E-Commerce
- Price Comparison
- Shopping Agents
- MCP
- Singapore
- Retail
---
