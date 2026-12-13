---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tenet-industries-openapi.yml
  format: yaml
  label: TenetOS API
  slug: tenetos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-industries/openapi/tenet-industries-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tenet Industries Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tenet Industries declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tenet Industries
provider_slug: tenet-industries
scheme_count: 2
schemes:
- description: The API docs page labels the REST surface "API key"; keys are managed via GET/POST /auth/api-keys and DELETE /auth/api-keys/{key_id}. The published OpenAPI declares no securitySchemes, so the header name is not stated.
  surface: TenetOS REST API (https://tenetindustries.com/api/v0)
  type: apiKey
- description: The MCP docs page labels the server "OAuth"; an unauthenticated POST returned 401 invalid_token.
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  metadata: https://tenetindustries.com/.well-known/oauth-authorization-server
  pkce: S256
  surface: MCP server (https://tenetindustries.com/mcp)
  type: oauth2
slug: tenet-industries-authentication
source_filename: tenet-industries-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Tenet Industries authentication\ngenerated: '2026-12-03'\nmethod: searched\nsource: https://tenetindustries.com/agents/api\ndocs: https://tenetindustries.com/agents/api\nschemes:\n- type: apiKey\n  surface: TenetOS REST API (https://tenetindustries.com/api/v0)\n  description: The API docs page labels the REST surface \"API key\"; keys are managed via GET/POST /auth/api-keys and DELETE /auth/api-keys/{key_id}. The published OpenAPI declares no securitySchemes, so the header name is not stated.\n- type: oauth2\n  surface: MCP server (https://tenetindustries.com/mcp)\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  dynamic_client_registration: true\n  metadata: https://tenetindustries.com/.well-known/oauth-authorization-server\n  description: The MCP docs page labels the server \"OAuth\"; an unauthenticated POST returned 401 invalid_token.\n"
source_yaml_url: https://artifacts.apis.io/tenet-industries/authentication/tenet-industries-authentication.yml
summary_line: 2 schemes
tags:
- Company
- PCB Assembly
- Electronics Manufacturing
- Hardware
- Manufacturing
- Automation
- MCP
- Y Combinator
- Germany
---
