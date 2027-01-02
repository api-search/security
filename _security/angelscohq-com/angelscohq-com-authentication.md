---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: angelscohq-com-aether-api-openapi.yml
  format: yaml
  label: ANGELS Aether API
  slug: angelscohq-com-aether-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-aether-api-openapi.yml
- filename: angelscohq-com-check-api-openapi.yml
  format: yaml
  label: ANGELS Check API
  slug: angelscohq-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-check-api-openapi.yml
- filename: angelscohq-com-find-api-openapi.yml
  format: yaml
  label: ANGELS Find API
  slug: angelscohq-com-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-find-api-openapi.yml
- filename: angelscohq-com-get-api-openapi.yml
  format: yaml
  label: ANGELS Get API
  slug: angelscohq-com-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-get-api-openapi.yml
- filename: angelscohq-com-mcp-api-openapi.yml
  format: yaml
  label: ANGELS MCP API
  slug: angelscohq-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-mcp-api-openapi.yml
- filename: angelscohq-com-negotiate-api-openapi.yml
  format: yaml
  label: ANGELS Negotiate API
  slug: angelscohq-com-negotiate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-negotiate-api-openapi.yml
- filename: angelscohq-com-offers-api-openapi.yml
  format: yaml
  label: ANGELS Offers API
  slug: angelscohq-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-offers-api-openapi.yml
- filename: angelscohq-com-quote-api-openapi.yml
  format: yaml
  label: ANGELS Quote API
  slug: angelscohq-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-quote-api-openapi.yml
- filename: angelscohq-com-search-api-openapi.yml
  format: yaml
  label: ANGELS Search API
  slug: angelscohq-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-search-api-openapi.yml
- filename: angelscohq-com-stats-api-openapi.yml
  format: yaml
  label: ANGELS Stats API
  slug: angelscohq-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-stats-api-openapi.yml
- filename: angelscohq-com-talk-api-openapi.yml
  format: yaml
  label: ANGELS Talk API
  slug: angelscohq-com-talk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-talk-api-openapi.yml
- filename: angelscohq-com-web-api-openapi.yml
  format: yaml
  label: ANGELS Web API
  slug: angelscohq-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-web-api-openapi.yml
- filename: angelscohq-com-x402-api-openapi.yml
  format: yaml
  label: ANGELS X402 API
  slug: angelscohq-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelscohq-com/openapi/angelscohq-com-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ANGELS Authentication
name_suffix: Authentication
oauth_flows: []
overview: ANGELS secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ANGELS
provider_slug: angelscohq-com
scheme_count: 1
schemes:
- description: x402 payment payload (base64)
  in: header
  name: x402
  parameter: X-PAYMENT
  sources:
  - openapi/angelscohq-com-services-openapi.yml
  type: apiKey
slug: angelscohq-com-authentication
source_filename: angelscohq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/angelscohq-com-services-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 payment payload (base64)\n  sources:\n  - openapi/angelscohq-com-services-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/angelscohq-com/authentication/angelscohq-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Agents
- MCP
- A2A
- x402
- Agent Discovery
- Agentic Commerce
- Search
- Web Scraping
- Data Extraction
---
