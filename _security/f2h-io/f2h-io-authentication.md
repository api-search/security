---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: File2Host Authentication
name_suffix: Authentication
oauth_flows: []
overview: File2Host declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: File2Host
provider_slug: f2h-io
scheme_count: 1
schemes:
- authorization_url: https://f2h.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  discovery:
  - https://api.f2h.io/.well-known/oauth-protected-resource/mcp
  - https://api.f2h.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.f2h.io
  name: oauth2
  pkce: S256 required
  registration_url: https://api.f2h.io/oauth/register
  resource: https://api.f2h.io/mcp
  revocation_url: https://api.f2h.io/oauth/revoke
  scopes:
  - files:read
  - files:write
  - files:delete
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  token_url: https://api.f2h.io/oauth/token
  type: oauth2
slug: f2h-io-authentication
source_filename: f2h-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://f2h.io/auth.md\n- https://api.f2h.io/.well-known/oauth-authorization-server\ndocs: https://f2h.io/auth.md\nsummary: F2H has no API keys. AI apps reach the MCP server at https://api.f2h.io/mcp with OAuth 2.1 (authorization code + PKCE S256), acting on the signed-in person's own account. Clients register via Client\n  ID Metadata Documents or RFC 7591 dynamic registration; tokens are resource-bound (RFC 8707); refresh tokens rotate on each use.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256 required\n  issuer: https://api.f2h.io\n  authorization_url: https://f2h.io/oauth/authorize\n  token_url: https://api.f2h.io/oauth/token\n  revocation_url: https://api.f2h.io/oauth/revoke\n  registration_url: https://api.f2h.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n \
  \ client_id_metadata_document_supported: true\n  resource: https://api.f2h.io/mcp\n  bearer_methods:\n  - header\n  scopes:\n  - files:read\n  - files:write\n  - files:delete\n  discovery:\n  - https://api.f2h.io/.well-known/oauth-protected-resource/mcp\n  - https://api.f2h.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/f2h-io/authentication/f2h-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- File Sharing
- File Hosting
- Cloud Storage
- MCP
- OAuth
- AI Agents
---
