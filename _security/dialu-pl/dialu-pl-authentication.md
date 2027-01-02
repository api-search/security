---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dialu-pl-feed-api-openapi.yml
  format: yaml
  label: Dialu.pl Feed API
  slug: dialu-pl-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-pl/openapi/dialu-pl-feed-api-openapi.yml
- filename: dialu-pl-numbers-api-openapi.yml
  format: yaml
  label: Dialu.pl Numbers API
  slug: dialu-pl-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-pl/openapi/dialu-pl-numbers-api-openapi.yml
- filename: dialu-pl-places-api-openapi.yml
  format: yaml
  label: Dialu.pl Places API
  slug: dialu-pl-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-pl/openapi/dialu-pl-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Dialu.pl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dialu.pl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dialu.pl
provider_slug: dialu-pl
scheme_count: 1
schemes:
- applies_to:
  - https://dialu.pl/api/v1
  - https://dialu.pl/mcp
  - https://dialu.pl/a2a
  description: The public API, the MCP server (https://dialu.pl/mcp) and the A2A agent (https://dialu.pl/a2a) need no key, no sign-up and no authentication; access is limited per client IP (30/min, 1000/day).
  name: anonymous
  type: none
slug: dialu-pl-authentication
source_filename: dialu-pl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dialu.pl authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://dialu.pl/developers\ndocs: https://dialu.pl/developers\nschemes:\n- type: none\n  name: anonymous\n  description: The public API, the MCP server (https://dialu.pl/mcp) and the A2A agent (https://dialu.pl/a2a) need no key, no sign-up and no authentication; access is limited per client IP (30/min, 1000/day).\n  applies_to:\n  - https://dialu.pl/api/v1\n  - https://dialu.pl/mcp\n  - https://dialu.pl/a2a\nnote: The OpenAPI document declares no securitySchemes, consistent with the docs.\n"
source_yaml_url: https://artifacts.apis.io/dialu-pl/authentication/dialu-pl-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Poland
- MCP
- A2A
---
