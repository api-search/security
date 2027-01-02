---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dialu-hu-feed-api-openapi.yml
  format: yaml
  label: Dialu.hu Feed API
  slug: dialu-hu-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-hu/openapi/dialu-hu-feed-api-openapi.yml
- filename: dialu-hu-numbers-api-openapi.yml
  format: yaml
  label: Dialu.hu Numbers API
  slug: dialu-hu-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-hu/openapi/dialu-hu-numbers-api-openapi.yml
- filename: dialu-hu-places-api-openapi.yml
  format: yaml
  label: Dialu.hu Places API
  slug: dialu-hu-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-hu/openapi/dialu-hu-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Dialu.hu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dialu.hu declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dialu.hu
provider_slug: dialu-hu
scheme_count: 1
schemes:
- applies_to:
  - https://dialu.hu/api/v1
  - https://dialu.hu/mcp
  - https://dialu.hu/a2a
  description: Anonymous access; usage is bounded by a per-client-IP allowance (30 requests a minute, 1000 a day).
  name: none
  type: none
slug: dialu-hu-authentication
source_filename: dialu-hu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dialu.hu authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://dialu.hu/developers/api\ndocs: https://dialu.hu/developers\nsummary: >-\n  No authentication. The public API, MCP server and A2A agent are open and read-only with no key and no sign-up; the OpenAPI declares no securitySchemes and the MCP docs state \"Authentication: none\".\nschemes:\n- name: none\n  type: none\n  description: Anonymous access; usage is bounded by a per-client-IP allowance (30 requests a minute, 1000 a day).\n  applies_to: [https://dialu.hu/api/v1, https://dialu.hu/mcp, https://dialu.hu/a2a]\n"
source_yaml_url: https://artifacts.apis.io/dialu-hu/authentication/dialu-hu-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Hungary
- MCP
- A2A
---
