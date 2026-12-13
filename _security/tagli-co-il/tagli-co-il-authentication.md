---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: tagli-co-il-catalog-api-openapi.yml
  format: yaml
  label: TAGLI Semantic Commerce Catalog API
  slug: tagli-co-il-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-catalog-api-openapi.yml
- filename: tagli-co-il-discovery-api-openapi.yml
  format: yaml
  label: TAGLI Semantic Commerce Discovery API
  slug: tagli-co-il-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-discovery-api-openapi.yml
- filename: tagli-co-il-search-api-openapi.yml
  format: yaml
  label: TAGLI Semantic Commerce Search API
  slug: tagli-co-il-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-search-api-openapi.yml
- filename: tagli-co-il-ucp-api-openapi.yml
  format: yaml
  label: TAGLI Universal Commerce Protocol (UCP) API
  slug: tagli-co-il-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-ucp-api-openapi.yml
- filename: tagli-co-il-mcp-api-openapi.yml
  format: yaml
  label: TAGLI MCP Server API
  slug: tagli-co-il-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-mcp-api-openapi.yml
- filename: tagli-co-il-quotes-api-openapi.yml
  format: yaml
  label: TAGLI Agentic Commerce Quotes API
  slug: tagli-co-il-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-quotes-api-openapi.yml
- filename: tagli-co-il-kg-api-openapi.yml
  format: yaml
  label: TAGLI Knowledge Graph API
  slug: tagli-co-il-kg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-kg-api-openapi.yml
- filename: tagli-co-il-pdf-api-openapi.yml
  format: yaml
  label: TAGLI Quote PDF API
  slug: tagli-co-il-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-pdf-api-openapi.yml
- filename: tagli-co-il-restricted-hold-api-openapi.yml
  format: yaml
  label: TAGLI Restricted HOLD API
  slug: tagli-co-il-restricted-hold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-restricted-hold-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: TAGLI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TAGLI secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TAGLI
provider_slug: tagli-co-il
scheme_count: 4
schemes:
- description: Optional registered agent API key (`tak_...`). Preferred over Authorization header on Basic-Auth-protected environments.
  in: header
  name: TagliAgentKey
  parameter: X-Tagli-Agent-Key
  sources:
  - openapi/tagli-co-il-openapi.json
  type: apiKey
- description: Optional registered agent Bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/tagli-co-il-openapi.json
  type: http
- description: Session token (`SES-...`) issued by `/agent/handshake` for partner/authenticated flows.
  in: header
  name: TagliSession
  parameter: X-Tagli-Session
  sources:
  - openapi/tagli-co-il-openapi.json
  type: apiKey
- description: Secret per-quote access token required for `/public-quote/{quote_id}/pdf`.
  in: query
  name: QuotePdfToken
  parameter: token
  sources:
  - openapi/tagli-co-il-openapi.json
  type: apiKey
slug: tagli-co-il-authentication
source_filename: tagli-co-il-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/tagli-co-il-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: TagliAgentKey\n  type: apiKey\n  in: header\n  parameter: X-Tagli-Agent-Key\n  description: Optional registered agent API key (`tak_...`). Preferred over Authorization header\n    on Basic-Auth-protected environments.\n  sources:\n  - openapi/tagli-co-il-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Optional registered agent Bearer token.\n  sources:\n  - openapi/tagli-co-il-openapi.json\n- name: TagliSession\n  type: apiKey\n  in: header\n  parameter: X-Tagli-Session\n  description: Session token (`SES-...`) issued by `/agent/handshake` for partner/authenticated\n    flows.\n  sources:\n  - openapi/tagli-co-il-openapi.json\n- name: QuotePdfToken\n  type: apiKey\n  in: query\n  parameter: token\n  description: Secret per-quote access token required for `/public-quote/{quote_id}/pdf`.\n\
  \  sources:\n  - openapi/tagli-co-il-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tagli-co-il/authentication/tagli-co-il-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- E-Commerce
- Promotional Products
- Israel
- B2B
- Manufacturing
- MCP
- Universal Commerce Protocol
- Agentic Commerce
---
