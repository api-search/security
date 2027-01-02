---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plotix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plotix declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Plotix
provider_slug: plotix-io
scheme_count: 2
schemes:
- evidence: https://plotix.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://plotix.io/oauth/authorize
      pkce: S256
      registrationUrl: https://plotix.io/oauth/register
      scopes:
      - mcp
      - editor
      tokenUrl: https://plotix.io/oauth/token
  name: oauth2
  token_endpoint_auth: none
  type: oauth2
- evidence: https://plotix.io/llms.txt
  format: Bearer <key>
  header: Authorization
  in: header
  name: agentKey
  scheme: bearer
  type: http
slug: plotix-io-authentication
source_filename: plotix-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://plotix.io/.well-known/oauth-authorization-server\n- https://plotix.io/.well-known/oauth-protected-resource\n- https://plotix.io/claude-code-cursor-architecture-diagrams\n- https://github.com/plotix-io/mcp\ndocs: https://plotix.io/docs\nsummary: 'The Plotix MCP server accepts a bearer token: either an OAuth 2.0 access token obtained through browser sign-in (authorization code with PKCE S256, public clients, dynamic registration) or an\n  agent key made in Settings. Keys belong to one workspace, are read-write or read-only, can expire after 30 days, 90 days or a year, and can be regenerated or revoked.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://plotix.io/oauth/authorize\n      tokenUrl: https://plotix.io/oauth/token\n      registrationUrl: https://plotix.io/oauth/register\n      pkce: S256\n      scopes:\n      - mcp\n      - editor\n  token_endpoint_auth:\
  \ none\n  evidence: https://plotix.io/.well-known/oauth-authorization-server\n- name: agentKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <key>\n  evidence: https://plotix.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/plotix-io/authentication/plotix-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Diagramming
- Architecture Diagrams
- MCP
- AI Agents
- Developer Tools
- Software Architecture
- Mermaid
---
