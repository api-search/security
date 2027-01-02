---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dialu-de-feed-api-openapi.yml
  format: yaml
  label: Dialu.de Feed API
  slug: dialu-de-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-de/openapi/dialu-de-feed-api-openapi.yml
- filename: dialu-de-numbers-api-openapi.yml
  format: yaml
  label: Dialu.de Numbers API
  slug: dialu-de-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-de/openapi/dialu-de-numbers-api-openapi.yml
- filename: dialu-de-places-api-openapi.yml
  format: yaml
  label: Dialu.de Places API
  slug: dialu-de-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-de/openapi/dialu-de-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Dialu.de Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dialu.de declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Dialu.de
provider_slug: dialu-de
scheme_count: 3
schemes:
- note: Read-only JSON over HTTPS, CORS open to every origin, no key.
  surface: Public API (https://dialu.de/api/v1)
  type: none
- note: 'Authentication: none'
  surface: MCP server (https://dialu.de/mcp)
  type: none
- note: 'Authentication: none'
  surface: A2A agent (https://dialu.de/a2a)
  type: none
slug: dialu-de-authentication
source_filename: dialu-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dialu.de authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://dialu.de/developers/api; https://dialu.de/developers/mcp; https://dialu.de/developers/a2a\ndocs: https://dialu.de/developers/api\nschemes:\n- type: none\n  surface: Public API (https://dialu.de/api/v1)\n  note: Read-only JSON over HTTPS, CORS open to every origin, no key.\n- type: none\n  surface: MCP server (https://dialu.de/mcp)\n  note: 'Authentication: none'\n- type: none\n  surface: A2A agent (https://dialu.de/a2a)\n  note: 'Authentication: none'\n"
source_yaml_url: https://artifacts.apis.io/dialu-de/authentication/dialu-de-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Germany
- MCP
- A2A
- Open Data
---
