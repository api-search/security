---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Asonix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Asonix declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Asonix
provider_slug: asonix-io
scheme_count: 2
schemes:
- authorization_endpoint: https://api.asonix.io/oauth/authorize
  client_id_metadata_document_supported: true
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  identity_provider: Google sign-in
  issuer: https://api.asonix.io
  pkce: S256
  registration_endpoint: https://api.asonix.io/oauth/register
  revocation_endpoint: https://api.asonix.io/oauth/revoke
  scopes:
  - workspace
  token_endpoint: https://api.asonix.io/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
- format: Bearer {token}
  header: Authorization
  in: header
  name: Asonix MCP token
  note: Generated on https://asonix.io/mcp after sign-in, for MCP clients that cannot sign in (MCP Registry entry io.asonix/asonix 1.2.0).
  scheme: bearer
  type: http
slug: asonix-io-authentication
source_filename: asonix-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.asonix.io/.well-known/oauth-authorization-server; https://api.asonix.io/.well-known/oauth-protected-resource; https://asonix.io/mcp\ndocs: https://asonix.io/mcp\nsummary: The Asonix MCP server (https://api.asonix.io/mcp) is an OAuth-protected resource. MCP clients that can sign in (Claude, ChatGPT, Claude Code, Codex, Cursor) use OAuth with Google sign-in; other clients send a workspace-generated MCP token as a Bearer header. A paid workspace is required.\nschemes:\n- type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://api.asonix.io\n  authorization_endpoint: https://api.asonix.io/oauth/authorize\n  token_endpoint: https://api.asonix.io/oauth/token\n  registration_endpoint: https://api.asonix.io/oauth/register\n  revocation_endpoint: https://api.asonix.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n\
  \  - client_secret_post\n  scopes:\n  - workspace\n  client_id_metadata_document_supported: true\n  identity_provider: Google sign-in\n- type: http\n  scheme: bearer\n  name: Asonix MCP token\n  in: header\n  header: Authorization\n  format: Bearer {token}\n  note: Generated on https://asonix.io/mcp after sign-in, for MCP clients that cannot sign in (MCP Registry entry io.asonix/asonix 1.2.0).\n"
source_yaml_url: https://artifacts.apis.io/asonix-io/authentication/asonix-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- App Store Optimization
- ASO
- Keyword Research
- Mobile App
- Apple App Store
- MCP
- Marketing
- Advertising Intelligence
---
