---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dialo-lv-feed-api-openapi.yml
  format: yaml
  label: Dialo.lv Feed API
  slug: dialo-lv-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lv/openapi/dialo-lv-feed-api-openapi.yml
- filename: dialo-lv-numbers-api-openapi.yml
  format: yaml
  label: Dialo.lv Numbers API
  slug: dialo-lv-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lv/openapi/dialo-lv-numbers-api-openapi.yml
- filename: dialo-lv-places-api-openapi.yml
  format: yaml
  label: Dialo.lv Places API
  slug: dialo-lv-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lv/openapi/dialo-lv-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Dialo.lv Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dialo.lv declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dialo.lv
provider_slug: dialo-lv
scheme_count: 1
schemes:
- applies_to:
  - https://dialo.lv/api/v1
  - https://dialo.lv/mcp
  - https://dialo.lv/a2a
  description: Read-only JSON over HTTPS, CORS open to every origin, no key.
  name: anonymous
  type: none
slug: dialo-lv-authentication
source_filename: dialo-lv-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://dialo.lv/developers/api\n- https://dialo.lv/developers/mcp\n- https://dialo.lv/developers/a2a\nschemes:\n- type: none\n  name: anonymous\n  description: Read-only JSON over HTTPS, CORS open to every origin, no key.\n  applies_to:\n  - https://dialo.lv/api/v1\n  - https://dialo.lv/mcp\n  - https://dialo.lv/a2a\nsummary: No authentication on the public API, MCP server or A2A agent; limits are enforced per client IP address.\ndocs: https://dialo.lv/developers/api\n"
source_yaml_url: https://artifacts.apis.io/dialo-lv/authentication/dialo-lv-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Latvia
- Telecommunications
- MCP
- A2A
---
