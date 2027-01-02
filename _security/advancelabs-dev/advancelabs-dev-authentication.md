---
anonymous_access: true
api_key_in: []
api_specs:
- filename: advancelabs-dev-openapi-generated.yml
  format: yaml
  label: AEO Toolkit HTTP API
  slug: aeo-toolkit-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advancelabs-dev/openapi/_ae-authored/advancelabs-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Advance Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Advance Labs declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Advance Labs
provider_slug: advancelabs-dev
scheme_count: 6
schemes:
- applies_to:
  - POST /api/audit/technical
  - AEO Research MCP server
  name: none
  note: No key, no account, no sign-up.
  type: none
- applies_to:
  - AEO Toolkit MCP server
  authorization_server: https://aeo.advancelabs.dev/api/mcp/oauth
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: aeo-toolkit-oauth
  note: Google's consent screen is the approval step; root /.well-known/oauth-* documents return 404 on purpose.
  pkce: true
  protected_resource_metadata: https://aeo.advancelabs.dev/.well-known/oauth-protected-resource/api/mcp/search/mcp
  scopes:
  - toolkit
  type: oauth2
- applies_to:
  - AEO Toolkit MCP search tools (legacy)
  name: google-bearer
  note: 'A raw Google access token as Authorization: Bearer.'
  scheme: bearer
  type: http
- applies_to:
  - AEO Toolkit MCP Bing tools (legacy)
  header: x-bing-api-key
  in: header
  name: x-bing-api-key
  type: apiKey
- applies_to:
  - keyed AEO Toolkit API
  name: aeo-toolkit-api-key
  note: Each account comes with an API key metered by plan; the header name is not published.
  type: apiKey
- applies_to:
  - GET /api/app/projects/{projectId}/export
  name: dashboard-session
  note: Uses the dashboard sign-in session; does not accept an API key or an MCP token.
  type: cookie
slug: advancelabs-dev-authentication
source_filename: advancelabs-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://advancelabs.dev/docs/aeo-toolkit/reference/tools\n- https://aeo.advancelabs.dev/.well-known/oauth-protected-resource/api/mcp/search/mcp\n- https://advancelabs.dev/guides/aeo-platform-api-and-mcp\n- https://advancelabs.dev/docs/aeo-toolkit/guides/reports-and-sharing\ndocs: https://advancelabs.dev/docs/aeo-toolkit/reference/tools\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - POST /api/audit/technical\n  - AEO Research MCP server\n  note: No key, no account, no sign-up.\n- name: aeo-toolkit-oauth\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  authorization_server: https://aeo.advancelabs.dev/api/mcp/oauth\n  protected_resource_metadata: https://aeo.advancelabs.dev/.well-known/oauth-protected-resource/api/mcp/search/mcp\n  scopes:\n  - toolkit\n  bearer_methods:\n  - header\n  applies_to:\n  - AEO Toolkit MCP server\n  note: Google's consent screen is\
  \ the approval step; root /.well-known/oauth-* documents return 404 on purpose.\n- name: google-bearer\n  type: http\n  scheme: bearer\n  applies_to:\n  - AEO Toolkit MCP search tools (legacy)\n  note: 'A raw Google access token as Authorization: Bearer.'\n- name: x-bing-api-key\n  type: apiKey\n  in: header\n  header: x-bing-api-key\n  applies_to:\n  - AEO Toolkit MCP Bing tools (legacy)\n- name: aeo-toolkit-api-key\n  type: apiKey\n  applies_to:\n  - keyed AEO Toolkit API\n  note: Each account comes with an API key metered by plan; the header name is not published.\n- name: dashboard-session\n  type: cookie\n  applies_to:\n  - GET /api/app/projects/{projectId}/export\n  note: Uses the dashboard sign-in session; does not accept an API key or an MCP token.\n"
source_yaml_url: https://artifacts.apis.io/advancelabs-dev/authentication/advancelabs-dev-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Answer Engine Optimization
- SEO
- MCP
- AI Visibility
- Open Source
- Agent Skills
- Canada
---
