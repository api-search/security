---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dialo-lt-feed-api-openapi.yml
  format: yaml
  label: Dialo.lt Feed API
  slug: dialo-lt-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-feed-api-openapi.yml
- filename: dialo-lt-numbers-api-openapi.yml
  format: yaml
  label: Dialo.lt Numbers API
  slug: dialo-lt-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-numbers-api-openapi.yml
- filename: dialo-lt-places-api-openapi.yml
  format: yaml
  label: Dialo.lt Places API
  slug: dialo-lt-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Dialo.lt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dialo.lt declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dialo.lt
provider_slug: dialo-lt
scheme_count: 1
schemes:
- description: 'Read-only JSON over HTTPS, CORS open to every origin, no key. MCP Authentication: none. A2A Authentication: none.'
  surface: public API, MCP server, A2A agent
  type: none
slug: dialo-lt-authentication
source_filename: dialo-lt-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dialo.lt authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://dialo.lt/developers/api\n- https://dialo.lt/developers/mcp\n- https://dialo.lt/developers/a2a\ndocs: https://dialo.lt/developers/api\nschemes:\n- type: none\n  surface: public API, MCP server, A2A agent\n  description: 'Read-only JSON over HTTPS, CORS open to every origin, no key. MCP\n    Authentication: none. A2A Authentication: none.'\nnote: The OpenAPI declares no securitySchemes; the Agent Card carries empty securitySchemes/security.\n"
source_yaml_url: https://artifacts.apis.io/dialo-lt/authentication/dialo-lt-authentication.yml
summary_line: 1 scheme
tags:
- Caller ID
- Phone Numbers
- Reverse Phone Lookup
- Spam Calls
- Lithuania
- Telecommunications
- MCP
- A2A
- Open Data
---
