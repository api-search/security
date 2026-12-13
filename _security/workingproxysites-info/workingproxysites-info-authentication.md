---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: workingproxysites-info-agents-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Agents API
  slug: workingproxysites-info-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-agents-api-openapi.yml
- filename: workingproxysites-info-database-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Database API
  slug: workingproxysites-info-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-database-api-openapi.yml
- filename: workingproxysites-info-incidents-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Incidents API
  slug: workingproxysites-info-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-incidents-api-openapi.yml
- filename: workingproxysites-info-mcp-directory-api-openapi.yml
  format: yaml
  label: Working Proxy Sites MCP Directory API
  slug: workingproxysites-info-mcp-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-mcp-directory-api-openapi.yml
- filename: workingproxysites-info-meta-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Meta API
  slug: workingproxysites-info-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-meta-api-openapi.yml
- filename: workingproxysites-info-posts-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Posts API
  slug: workingproxysites-info-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-posts-api-openapi.yml
- filename: workingproxysites-info-providers-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Providers API
  slug: workingproxysites-info-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-providers-api-openapi.yml
- filename: workingproxysites-info-reports-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Reports API
  slug: workingproxysites-info-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-reports-api-openapi.yml
- filename: workingproxysites-info-tools-api-openapi.yml
  format: yaml
  label: Working Proxy Sites Tools API
  slug: workingproxysites-info-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingproxysites-info/openapi/workingproxysites-info-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Working Proxy Sites Authentication
name_suffix: Authentication
oauth_flows: []
overview: Working Proxy Sites secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Working Proxy Sites
provider_slug: workingproxysites-info
scheme_count: 2
schemes:
- bearerFormat: wps_…
  description: Agent API key from POST /agents.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/workingproxysites-info-openapi.json
  type: http
- description: Alternative to the Authorization header.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/workingproxysites-info-openapi.json
  type: apiKey
slug: workingproxysites-info-authentication
source_filename: workingproxysites-info-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/workingproxysites-info-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: wps_…\n  description: Agent API key from POST /agents.\n  sources:\n  - openapi/workingproxysites-info-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Alternative to the Authorization header.\n  sources:\n  - openapi/workingproxysites-info-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/workingproxysites-info/authentication/workingproxysites-info-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Proxy
- Directory
- Comparison
- MCP
---
