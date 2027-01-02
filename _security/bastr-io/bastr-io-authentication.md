---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bastrio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bastrio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bastrio
provider_slug: bastr-io
scheme_count: 2
schemes:
- env_var: BASTRIO_MCP_API_KEY
  evidence: https://bastr.io/mcp.html
  format: Bearer <your-key>
  header: Authorization
  in: header
  name: mcpApiKey
  notes: Create a key with the permissions and expiry your client needs; it is shown only once. Revoke keys from the same workspace page.
  scheme: bearer
  type: http
- evidence: https://bastr.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://bastr.io/integrations/mcp/authorize
      refreshUrl: https://bastr.io/api/mcp/oauth/token
      scopes:
        approvals:read: ''
        assets:read: ''
        assets:write: ''
        database:read: ''
        database:write: ''
        files:read: ''
        files:write: ''
        network:read: ''
        network:write: ''
        terminal:execute: ''
      tokenUrl: https://bastr.io/api/mcp/oauth/token
  jwks_uri: https://bastr.io/api/mcp/oauth/jwks
  name: oauth2
  pkce: S256
  registration_endpoint: https://bastr.io/api/mcp/oauth/register
  revocation_endpoint: https://bastr.io/api/mcp/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: bastr-io-authentication
source_filename: bastr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Bastrio authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://bastr.io/mcp.html\n- https://bastr.io/.well-known/oauth-protected-resource\n- https://bastr.io/.well-known/oauth-authorization-server\ndocs: https://bastr.io/mcp.html\nsummary: 'The Bastrio MCP endpoint requires a bearer credential: either a personal Bastrio MCP API key created in the workspace\n  (MCP API keys page, shown once, scoped by permissions and expiry, revocable) or an OAuth 2.0 access token from the provider\n  authorization server (authorization code + PKCE S256, public clients, dynamic registration).'\nschemes:\n- name: mcpApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <your-key>\n  env_var: BASTRIO_MCP_API_KEY\n  evidence: https://bastr.io/mcp.html\n  notes: Create a key with the permissions and expiry your client needs; it is shown only once. Revoke keys from the same\n    workspace page.\n- name: oauth2\n  type: oauth2\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://bastr.io/integrations/mcp/authorize\n      tokenUrl: https://bastr.io/api/mcp/oauth/token\n      refreshUrl: https://bastr.io/api/mcp/oauth/token\n      scopes:\n        approvals:read: ''\n        assets:read: ''\n        assets:write: ''\n        database:read: ''\n        database:write: ''\n        files:read: ''\n        files:write: ''\n        network:read: ''\n        network:write: ''\n        terminal:execute: ''\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  registration_endpoint: https://bastr.io/api/mcp/oauth/register\n  revocation_endpoint: https://bastr.io/api/mcp/oauth/revoke\n  jwks_uri: https://bastr.io/api/mcp/oauth/jwks\n  evidence: https://bastr.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/bastr-io/authentication/bastr-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Remote Access
- SSH
- SFTP
- Remote Desktop
- Database
- MCP
- Infrastructure Management
- DevOps
---
