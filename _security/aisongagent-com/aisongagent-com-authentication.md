---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aisongagent-com-tools-api-openapi.yml
  format: yaml
  label: AISongAgent.com Tools API
  slug: aisongagent-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aisongagent-com/openapi/aisongagent-com-tools-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AISongAgent.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: AISongAgent.com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AISongAgent.com
provider_slug: aisongagent-com
scheme_count: 2
schemes:
- authorization_endpoint: https://aisongagent.com/api/auth/mcp/authorize
  evidence: https://aisongagent.com/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration: Client ID Metadata Document or dynamic client registration
  scopes:
  - openid
  - profile
  - email
  - offline_access
  surface: MCP server https://aisongagent.com/mcp
  token_endpoint: https://aisongagent.com/api/auth/mcp/token
  type: oauth2
- evidence: https://aisongagent.com/mcp/server-card
  header: Authorization
  in: header
  name: apiKey
  note: Keys are created in Settings -> API keys. The MCP server card states the Authorization header carries an OAuth bearer token or an API key; the REST docs do not name the header.
  surface: REST API /api/v1/tools and MCP
  type: apiKey
slug: aisongagent-com-authentication
source_filename: aisongagent-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aisongagent.com/mcp-server\ndocs: https://aisongagent.com/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: MCP server https://aisongagent.com/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://aisongagent.com/api/auth/mcp/authorize\n  token_endpoint: https://aisongagent.com/api/auth/mcp/token\n  registration: Client ID Metadata Document or dynamic client registration\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  evidence: https://aisongagent.com/.well-known/oauth-authorization-server\n- name: apiKey\n  type: apiKey\n  surface: REST API /api/v1/tools and MCP\n  in: header\n  header: Authorization\n  note: Keys are created in Settings -> API keys. The MCP server card states the Authorization header carries an OAuth bearer token or an API key; the REST docs do not name the header.\n  evidence: https://aisongagent.com/mcp/server-card\n\
  summary: MCP clients sign in with OAuth 2.1 + PKCE; scripts use an account API key that spends the account credits and can be revoked in Settings.\n"
source_yaml_url: https://artifacts.apis.io/aisongagent-com/authentication/aisongagent-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Music
- Songwriting
- Lyrics
- MCP
- Generative AI
---
