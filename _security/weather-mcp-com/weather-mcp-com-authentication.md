---
anonymous_access: false
api_key_in: []
api_specs:
- filename: weather-mcp-com-openapi.yml
  format: yaml
  label: Weather MCP REST API
  slug: weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weather-mcp-com/openapi/weather-mcp-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Weather MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weather MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Weather MCP
provider_slug: weather-mcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://weather-mcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/weather-mcp-com-openapi.yml
  type: http
slug: weather-mcp-com-authentication
source_filename: weather-mcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/weather-mcp-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://weather-mcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/weather-mcp-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/weather-mcp-com/authentication/weather-mcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Weather
- Forecast
- Air Quality
- MCP
- Climate Data
- AI Agents
- Geospatial
---
