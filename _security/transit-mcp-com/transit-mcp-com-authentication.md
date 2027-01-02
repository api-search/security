---
anonymous_access: false
api_key_in: []
api_specs:
- filename: transit-mcp-com-feedback-api-openapi.yml
  format: yaml
  label: Transit MCP Feedback API
  slug: transit-mcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-feedback-api-openapi.yml
- filename: transit-mcp-com-maps-api-openapi.yml
  format: yaml
  label: Transit MCP Maps API
  slug: transit-mcp-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-maps-api-openapi.yml
- filename: transit-mcp-com-transit-api-openapi.yml
  format: yaml
  label: Transit MCP Transit API
  slug: transit-mcp-com-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-transit-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Transit MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transit MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Transit MCP
provider_slug: transit-mcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://transit-mcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/transit-mcp-com-openapi.json
  type: http
slug: transit-mcp-com-authentication
source_filename: transit-mcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/transit-mcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://transit-mcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/transit-mcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/transit-mcp-com/authentication/transit-mcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Public Transport
- AI Integration
- Real-Time Data
---
