---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: writesonic-business-api-api-openapi.yml
  format: yaml
  label: Writesonic Business API
  slug: writesonic-business-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-business-api-api-openapi.yml
- filename: writesonic-business-api-openapi.yml
  format: yaml
  label: Writesonic Business API
  slug: writesonic-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-business-api-openapi.yml
- filename: writesonic-content-refresh-export-api-openapi.yml
  format: yaml
  label: Writesonic Content Refresh Export API
  slug: writesonic-content-refresh-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-content-refresh-export-api-openapi.yml
- filename: writesonic-generic-api-openapi.yml
  format: yaml
  label: Writesonic Generic API
  slug: writesonic-generic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-generic-api-openapi.yml
- filename: writesonic-geo-presence-export-api-openapi.yml
  format: yaml
  label: Writesonic Geo Presence Export API
  slug: writesonic-geo-presence-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-geo-presence-export-api-openapi.yml
- filename: writesonic-reports-api-openapi.yml
  format: yaml
  label: Writesonic Reports API
  slug: writesonic-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-reports-api-openapi.yml
- filename: writesonic-seo-auditor-export-api-openapi.yml
  format: yaml
  label: Writesonic SEO Auditor Export API
  slug: writesonic-seo-auditor-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-seo-auditor-export-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Writesonic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Writesonic secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Writesonic
provider_slug: writesonic
scheme_count: 2
schemes:
- description: Writesonic API key
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/writesonic-agents-api-openapi.yml
  type: apiKey
- in: header
  name: APIKeyHeader
  parameter: X-API-KEY
  sources:
  - openapi/writesonic-geo-api-openapi.yml
  type: apiKey
slug: writesonic-authentication
source_filename: writesonic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/writesonic-agents-api-openapi.yml, openapi/writesonic-geo-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Writesonic API key\n  sources:\n  - openapi/writesonic-agents-api-openapi.yml\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/writesonic-geo-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/writesonic/authentication/writesonic-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Artificial Intelligence
- Generative Engine Optimization
- SEO
- Content Generation
- Marketing
- MCP
- AI Agents
---
