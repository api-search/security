---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ecominsights-io-brands-api-openapi.yml
  format: yaml
  label: Ecominsights Brands API
  slug: ecominsights-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-brands-api-openapi.yml
- filename: ecominsights-io-categories-api-openapi.yml
  format: yaml
  label: Ecominsights Categories API
  slug: ecominsights-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-categories-api-openapi.yml
- filename: ecominsights-io-keywords-api-openapi.yml
  format: yaml
  label: Ecominsights Keywords API
  slug: ecominsights-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-keywords-api-openapi.yml
- filename: ecominsights-io-me-api-openapi.yml
  format: yaml
  label: Ecominsights Me API
  slug: ecominsights-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-me-api-openapi.yml
- filename: ecominsights-io-products-api-openapi.yml
  format: yaml
  label: Ecominsights Products API
  slug: ecominsights-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-products-api-openapi.yml
- filename: ecominsights-io-sellers-api-openapi.yml
  format: yaml
  label: Ecominsights Sellers API
  slug: ecominsights-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-sellers-api-openapi.yml
- filename: ecominsights-io-usage-api-openapi.yml
  format: yaml
  label: Ecominsights Usage API
  slug: ecominsights-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-usage-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ecominsights Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ecominsights secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ecominsights
provider_slug: ecominsights-io
scheme_count: 3
schemes:
- description: 'Authorization: Bearer ei_live_…'
  name: bearer
  scheme: bearer
  sources:
  - openapi/ecominsights-io-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/ecominsights-io-openapi.yml
  type: apiKey
- applies_to: https://api.ecominsights.io/functions/v1/mcp
  description: MCP clients (claude.ai, ChatGPT, Claude Code) sign in to Ecominsights and click Allow; protected-resource metadata names authorization server https://api.ecominsights.io/functions/v1/mcp with scope ecominsights.
  name: mcp-oauth
  sources:
  - https://api.ecominsights.io/functions/v1/mcp/.well-known/oauth-protected-resource
  - https://app.ecominsights.io/developers/docs
  type: oauth2
slug: ecominsights-io-authentication
source_filename: ecominsights-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.ecominsights.io/developers/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer ei_live_…'\n  sources:\n  - openapi/ecominsights-io-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/ecominsights-io-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://api.ecominsights.io/functions/v1/mcp\n  description: MCP clients (claude.ai, ChatGPT, Claude Code) sign in to Ecominsights and click Allow; protected-resource metadata names authorization server https://api.ecominsights.io/functions/v1/mcp with scope ecominsights.\n  sources:\n  - https://api.ecominsights.io/functions/v1/mcp/.well-known/oauth-protected-resource\n  - https://app.ecominsights.io/developers/docs\ndocs: https://app.ecominsights.io/developers/docs\nderived_from:\
  \ openapi/ecominsights-io-openapi.yml\nkey_prefix: ei_live_\nkey_management: Create a key on the Developers page (https://app.ecominsights.io/developers). Every plan, including Free, can create an API key.\n"
source_yaml_url: https://artifacts.apis.io/ecominsights-io/authentication/ecominsights-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Amazon
- E-Commerce
- Market Intelligence
- Analytics
- Keyword Research
- MCP
- Sellers
---
