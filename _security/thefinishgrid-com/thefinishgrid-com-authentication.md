---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thefinishgrid-com-discovery-api-openapi.yml
  format: yaml
  label: Finish Grid Discovery API
  slug: thefinishgrid-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefinishgrid-com/openapi/thefinishgrid-com-discovery-api-openapi.yml
- filename: thefinishgrid-com-mcp-api-openapi.yml
  format: yaml
  label: Finish Grid MCP API
  slug: thefinishgrid-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefinishgrid-com/openapi/thefinishgrid-com-mcp-api-openapi.yml
- filename: thefinishgrid-com-tasks-api-openapi.yml
  format: yaml
  label: Finish Grid Tasks API
  slug: thefinishgrid-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefinishgrid-com/openapi/thefinishgrid-com-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Finish Grid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finish Grid secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Finish Grid
provider_slug: thefinishgrid-com
scheme_count: 1
schemes:
- bearerFormat: fg_ API token
  description: Static per-user token created at https://thefinishgrid.com/users/settings?section=mcp. Acts as that user; revocable there at any time.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/thefinishgrid-com-openapi.json
  type: http
slug: thefinishgrid-com-authentication
source_filename: thefinishgrid-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thefinishgrid-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: fg_ API token\n  description: Static per-user token created at https://thefinishgrid.com/users/settings?section=mcp.\n    Acts as that user; revocable there at any time.\n  sources:\n  - openapi/thefinishgrid-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thefinishgrid-com/authentication/thefinishgrid-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Productivity
- Task Management
- Software-as-a-Service
- Personal Development
- Company
---
