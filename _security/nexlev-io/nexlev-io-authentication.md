---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nexlev-io-openapi-generated.yml
  format: yaml
  label: NexLev API
  slug: nexlev-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexlev-io/openapi/_ae-authored/nexlev-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: NexLev Authentication
name_suffix: Authentication
oauth_flows: []
overview: NexLev declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: NexLev
provider_slug: nexlev-io
scheme_count: 3
schemes:
- applies_to: NexLev API (https://prod.dashboard.nexlev.io/api/external/*)
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  key_management:
    create: https://dashboard.nexlev.io/nexlev-api/create-api-key
    manage: https://dashboard.nexlev.io/nexlev-api/manage-api-key
    one_active_key: true
    shown_once: true
  name: bearer
  scheme: bearer
  type: http
  unauthenticated:
    body:
      details: Missing or invalid API key.
      error: Unauthorized
    status: 401
- applies_to: NexLev MCP (https://prod.dashboard.nexlev.io/api/mcp)
  authorization_endpoint: https://prod.dashboard.nexlev.io/api/mcp/oauth/authorize
  metadata: https://prod.dashboard.nexlev.io/.well-known/oauth-authorization-server
  name: mcp-oauth
  registration_endpoint: https://prod.dashboard.nexlev.io/api/mcp/oauth/register
  scopes:
  - openid
  - profile
  - email
  source: https://docs.nexlev.io/docs/mcp/quickstart
  token_endpoint: https://prod.dashboard.nexlev.io/api/mcp/oauth/token
  type: oauth2
- applies_to: NexLev MCP
  name: mcp-api-key
  note: 'Per the MCP server 401 body: API key in Authorization header (Bearer nlv_...), x-api-key header, or api_key query parameter.'
  type: apiKey
slug: nexlev-io-authentication
source_filename: nexlev-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.nexlev.io/docs/api/authentication\ndocs: https://docs.nexlev.io/docs/api/authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  applies_to: NexLev API (https://prod.dashboard.nexlev.io/api/external/*)\n  key_management:\n    create: https://dashboard.nexlev.io/nexlev-api/create-api-key\n    manage: https://dashboard.nexlev.io/nexlev-api/manage-api-key\n    one_active_key: true\n    shown_once: true\n  unauthenticated:\n    status: 401\n    body:\n      error: Unauthorized\n      details: Missing or invalid API key.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: NexLev MCP (https://prod.dashboard.nexlev.io/api/mcp)\n  authorization_endpoint: https://prod.dashboard.nexlev.io/api/mcp/oauth/authorize\n  token_endpoint: https://prod.dashboard.nexlev.io/api/mcp/oauth/token\n  registration_endpoint: https://prod.dashboard.nexlev.io/api/mcp/oauth/register\n\
  \  scopes:\n  - openid\n  - profile\n  - email\n  metadata: https://prod.dashboard.nexlev.io/.well-known/oauth-authorization-server\n  source: https://docs.nexlev.io/docs/mcp/quickstart\n- name: mcp-api-key\n  type: apiKey\n  applies_to: NexLev MCP\n  note: 'Per the MCP server 401 body: API key in Authorization header (Bearer nlv_...), x-api-key header, or api_key query parameter.'\n"
source_yaml_url: https://artifacts.apis.io/nexlev-io/authentication/nexlev-io-authentication.yml
summary_line: 3 schemes
tags:
- YouTube
- Creator Tools
- Analytics
- Video
- Niche Research
- MCP
- AI Agents
- n8n
---
