---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: recallkitchen-com-mcp-api-openapi.yml
  format: yaml
  label: Recall Kitchen MCP API
  slug: recallkitchen-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-mcp-api-openapi.yml
- filename: recallkitchen-com-recalls-api-openapi.yml
  format: yaml
  label: Recall Kitchen Recalls API
  slug: recallkitchen-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-recalls-api-openapi.yml
- filename: recallkitchen-com-scan-api-openapi.yml
  format: yaml
  label: Recall Kitchen Scan API
  slug: recallkitchen-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-scan-api-openapi.yml
- filename: recallkitchen-com-search-api-openapi.yml
  format: yaml
  label: Recall Kitchen Search API
  slug: recallkitchen-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-search-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Recall Kitchen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recall Kitchen secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Recall Kitchen
provider_slug: recallkitchen-com
scheme_count: 3
schemes:
- description: 'API key as X-API-Key: rk_.... Required for Grok. Same keys as Bearer.'
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/recallkitchen-com-openapi.yml
  type: apiKey
- bearerFormat: rk
  description: 'API key as Authorization: Bearer rk_.... Claude and Cursor can use this. Grok must not: its HTTP MCP client treats Bearer as OAuth.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/recallkitchen-com-openapi.yml
  type: http
- description: Logged-in app session cookie. Required for POST /api/scan/stream.
  in: cookie
  name: cookieAuth
  parameter: user-session
  sources:
  - openapi/recallkitchen-com-openapi.yml
  type: apiKey
slug: recallkitchen-com-authentication
source_filename: recallkitchen-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/recallkitchen-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key as X-API-Key: rk_.... Required for Grok. Same keys as Bearer.'\n  sources:\n  - openapi/recallkitchen-com-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: rk\n  description: 'API key as Authorization: Bearer rk_.... Claude and Cursor can use this. Grok\n    must not: its HTTP MCP client treats Bearer as OAuth.'\n  sources:\n  - openapi/recallkitchen-com-openapi.yml\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: user-session\n  description: Logged-in app session cookie. Required for POST /api/scan/stream.\n  sources:\n  - openapi/recallkitchen-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/recallkitchen-com/authentication/recallkitchen-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Recall
- Alerts
- Food Safety
---
