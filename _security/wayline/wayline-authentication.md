---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wayline-openapi-generated.yml
  format: yaml
  label: Wayline API
  slug: wayline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayline/openapi/_ae-authored/wayline-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Wayline Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wayline declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Wayline
provider_slug: wayline
scheme_count: 3
schemes:
- details: Created by an organization admin in Organization Settings → Developer → API key; expiry 30, 90 (default), 180 or 365 days (every key expires); shown once; up to 25 keys per organization; delete to revoke at once. Full read and write access for its organization; writes are not attributed to a person.
  header: 'Authorization: Bearer wapi_…'
  name: apiKey
  prefix: wapi_
  scheme: bearer
  surface: REST and MCP
  type: http
- details: Its own key that can send leads and nothing else; organization named with ?organization=. Call it from your server, never from the browser.
  header: 'Authorization: Bearer <lead key>'
  name: leadKey
  scheme: bearer
  surface: POST /v1/leads only
  type: http
- details: Clients identify with a Client ID Metadata Document; user chooses read-only or "Make changes"; the connection refreshes itself.
  flow: authorizationCode with PKCE
  metadata: https://app.wayline.com/.well-known/oauth-authorization-server
  name: mcpOAuth
  protected_resource: https://mcp.wayline.com/.well-known/oauth-protected-resource
  surface: MCP server (https://mcp.wayline.com)
  type: oauth2
slug: wayline-authentication
source_filename: wayline-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wayline authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.wayline.com/authentication.md\ndocs: https://docs.wayline.com/authentication.md\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  surface: REST and MCP\n  header: 'Authorization: Bearer wapi_…'\n  prefix: wapi_\n  details: Created by an organization admin in Organization Settings → Developer → API key; expiry 30, 90 (default),\n    180 or 365 days (every key expires); shown once; up to 25 keys per organization; delete to revoke at once. Full\n    read and write access for its organization; writes are not attributed to a person.\n- name: leadKey\n  type: http\n  scheme: bearer\n  surface: POST /v1/leads only\n  header: 'Authorization: Bearer <lead key>'\n  details: Its own key that can send leads and nothing else; organization named with ?organization=. Call it from\n    your server, never from the browser.\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode with\
  \ PKCE\n  surface: MCP server (https://mcp.wayline.com)\n  metadata: https://app.wayline.com/.well-known/oauth-authorization-server\n  protected_resource: https://mcp.wayline.com/.well-known/oauth-protected-resource\n  details: Clients identify with a Client ID Metadata Document; user chooses read-only or \"Make changes\"; the connection\n    refreshes itself.\nerrors:\n- status: 401\n  code: missing_api_key\n- status: 401\n  code: invalid_api_key\n- status: 401\n  code: missing_credentials\n  surface: mcp\n- status: 401\n  code: invalid_token\n  surface: mcp\ndocs_pages:\n- https://docs.wayline.com/authentication.md\n- https://docs.wayline.com/leads.md\n- https://docs.wayline.com/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/wayline/authentication/wayline-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Property Management
- Multifamily
- Real Estate
- Artificial Intelligence
- Leasing
- Maintenance
- Call Center
- MCP
---
