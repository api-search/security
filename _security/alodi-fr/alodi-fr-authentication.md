---
anonymous_access: true
api_key_in: []
api_specs:
- filename: alodi-fr-feed-api-openapi.yml
  format: yaml
  label: Alodi.fr Feed API
  slug: alodi-fr-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alodi-fr/openapi/alodi-fr-feed-api-openapi.yml
- filename: alodi-fr-numbers-api-openapi.yml
  format: yaml
  label: Alodi.fr Numbers API
  slug: alodi-fr-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alodi-fr/openapi/alodi-fr-numbers-api-openapi.yml
- filename: alodi-fr-places-api-openapi.yml
  format: yaml
  label: Alodi.fr Places API
  slug: alodi-fr-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alodi-fr/openapi/alodi-fr-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Alodi.fr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alodi.fr declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Alodi.fr
provider_slug: alodi-fr
scheme_count: 3
schemes:
- note: Read-only JSON over HTTPS, CORS open to every origin, no key.
  surface: public API
  type: none
- note: 'Authentication: none'
  surface: MCP server
  type: none
- note: 'Authentication: none'
  surface: A2A agent
  type: none
slug: alodi-fr-authentication
source_filename: alodi-fr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Alodi.fr authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://alodi.fr/developers/api\ndocs: https://alodi.fr/developers\nschemes:\n- type: none\n  surface: public API\n  note: Read-only JSON over HTTPS, CORS open to every origin, no key.\n- type: none\n  surface: MCP server\n  note: 'Authentication: none'\n- type: none\n  surface: A2A agent\n  note: 'Authentication: none'\nnote: No securitySchemes in the OpenAPI; access is keyless and limited per client IP.\n"
source_yaml_url: https://artifacts.apis.io/alodi-fr/authentication/alodi-fr-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- France
- MCP
- A2A
---
