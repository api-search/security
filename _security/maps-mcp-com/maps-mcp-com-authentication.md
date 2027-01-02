---
anonymous_access: false
api_key_in: []
api_specs:
- filename: maps-mcp-com-openapi.yml
  format: yaml
  label: Maps MCP API
  slug: maps-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maps-mcp-com/openapi/maps-mcp-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Maps MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Maps MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Maps MCP
provider_slug: maps-mcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://maps-mcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/maps-mcp-com-openapi.yml
  type: http
slug: maps-mcp-com-authentication
source_filename: maps-mcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/maps-mcp-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://maps-mcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/maps-mcp-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/maps-mcp-com/authentication/maps-mcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Maps
- Geocoding
- Places
- Public Transit
- MCP
- Open Data
- Geospatial
---
