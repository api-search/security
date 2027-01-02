---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: riften-all-sites-api-openapi.yml
  format: yaml
  label: Riften All Sites API
  slug: riften-all-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-all-sites-api-openapi.yml
- filename: riften-campuses-api-openapi.yml
  format: yaml
  label: Riften Campuses API
  slug: riften-campuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-campuses-api-openapi.yml
- filename: riften-data-api-openapi.yml
  format: yaml
  label: Riften Data API
  slug: riften-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-data-api-openapi.yml
- filename: riften-equities-api-openapi.yml
  format: yaml
  label: Riften Equities API
  slug: riften-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-equities-api-openapi.yml
- filename: riften-geospatial-api-openapi.yml
  format: yaml
  label: Riften Geospatial API
  slug: riften-geospatial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-geospatial-api-openapi.yml
- filename: riften-grid-generation-api-openapi.yml
  format: yaml
  label: Riften Grid & Generation API
  slug: riften-grid-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-grid-generation-api-openapi.yml
- filename: riften-grid-pricing-api-openapi.yml
  format: yaml
  label: Riften Grid & Pricing API
  slug: riften-grid-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-grid-pricing-api-openapi.yml
- filename: riften-mcp-api-openapi.yml
  format: yaml
  label: Riften MCP API
  slug: riften-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-mcp-api-openapi.yml
- filename: riften-metadata-discovery-api-openapi.yml
  format: yaml
  label: Riften Metadata & Discovery API
  slug: riften-metadata-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-metadata-discovery-api-openapi.yml
- filename: riften-permitting-regulatory-api-openapi.yml
  format: yaml
  label: Riften Permitting & Regulatory API
  slug: riften-permitting-regulatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-permitting-regulatory-api-openapi.yml
- filename: riften-satellite-signals-api-openapi.yml
  format: yaml
  label: Riften Satellite Signals API
  slug: riften-satellite-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-satellite-signals-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Riften Authentication
name_suffix: Authentication
oauth_flows: []
overview: Riften secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Riften
provider_slug: riften
scheme_count: 2
schemes:
- bearerFormat: Riften API Key
  description: 'Institutional Bearer API key issued by Riften (Authorization: Bearer <RIFTEN_API_KEY>). Omit auth and pass ?sample=1 for a free 10-row evaluation slice.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/riften-openapi.yml
  type: http
- description: Alternative header for passing a Riften API key.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/riften-openapi.yml
  type: apiKey
slug: riften-authentication
source_filename: riften-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/riften-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Riften API Key\n  description: 'Institutional Bearer API key issued by Riften (Authorization: Bearer <RIFTEN_API_KEY>).\n    Omit auth and pass ?sample=1 for a free 10-row evaluation slice.'\n  sources:\n  - openapi/riften-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Alternative header for passing a Riften API key.\n  sources:\n  - openapi/riften-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/riften/authentication/riften-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Language Models
- Research
- Data Center
- Infrastructure Data
- Geospatial
- MCP
---
