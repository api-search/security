---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RocketSDR Authentication
name_suffix: Authentication
oauth_flows: []
overview: RocketSDR declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RocketSDR
provider_slug: rocketsdr
scheme_count: 2
schemes:
- authorization_url: https://api.rocketsdr.ai/api/mcp/oauth/authorize
  bearer: 'Authorization: Bearer YOUR_ACCESS_TOKEN'
  client_id: rocketsdr
  discovery: https://api.rocketsdr.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  scopes:
  - mcp
  token_url: https://api.rocketsdr.ai/api/mcp/oauth/token
  type: oauth2
- header: X-API-Key
  in: header
  name: api_key
  provisioning: Settings -> Integrations -> MCP API Keys
  type: apiKey
slug: rocketsdr-authentication
source_filename: rocketsdr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.rocketsdr.ai/docs/mcp-llm.md\ndocs: https://www.rocketsdr.ai/docs/mcp\nsummary: The RocketSDR MCP gateway accepts an OAuth 2.0 bearer token (preferred for Claude/ChatGPT remote connectors;\n  public client id rocketsdr, no secret, PKCE S256) or an X-API-Key header for scripts and legacy clients. Either\n  maps to a single RocketSDR account.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://api.rocketsdr.ai/api/mcp/oauth/authorize\n  token_url: https://api.rocketsdr.ai/api/mcp/oauth/token\n  scopes:\n  - mcp\n  pkce: S256\n  client_id: rocketsdr\n  discovery: https://api.rocketsdr.ai/.well-known/oauth-authorization-server\n  bearer: 'Authorization: Bearer YOUR_ACCESS_TOKEN'\n- name: api_key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  provisioning: Settings -> Integrations -> MCP API Keys\n"
source_yaml_url: https://artifacts.apis.io/rocketsdr/authentication/rocketsdr-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sales
- Sales Development
- Outbound
- Lead Generation
- AI Agents
- MCP
- Email Outreach
---
