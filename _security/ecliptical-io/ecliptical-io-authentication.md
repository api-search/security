---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Ecliptical Software Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ecliptical Software declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ecliptical Software
provider_slug: ecliptical-io
scheme_count: 1
schemes:
- authorization_endpoint: https://voipms-mcp.ecliptical.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_endpoint: https://voipms-mcp.ecliptical.io/oauth/device_authorization
  evidence: 'POST https://voipms-mcp.ecliptical.io/mcp (initialize) -> 401 {"error":"unauthorized"}, WWW-Authenticate: Bearer resource_metadata="https://voipms-mcp.ecliptical.io/.well-known/oauth-protected-resource/mcp"'
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://voipms-mcp.ecliptical.io
  jwks_uri: https://voipms-mcp.ecliptical.io/oauth/jwks.json
  name: oauth2
  pkce:
  - S256
  protected_resource_metadata: https://voipms-mcp.ecliptical.io/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://voipms-mcp.ecliptical.io/oauth/register
  revocation_endpoint: https://voipms-mcp.ecliptical.io/oauth/revoke
  scopes_ref: scopes/ecliptical-io-scopes.yml
  token_endpoint: https://voipms-mcp.ecliptical.io/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  - private_key_jwt
  type: oauth2
slug: ecliptical-io-authentication
source_filename: ecliptical-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://voipms-mcp.ecliptical.io/.well-known/oauth-authorization-server\ndocs: https://voipms-mcp.ecliptical.io/connect\nsummary: The MCP endpoint answers anonymous requests with 401 and a WWW-Authenticate Bearer challenge naming its\n  protected-resource metadata; clients discover the OAuth 2.1 authorization server (the same host) from it. Authorization\n  code with PKCE S256, refresh tokens and the device authorization grant (used by the local voipms-mcp login command)\n  are supported, with dynamic client registration and client ID metadata documents. VoIP.ms API credentials are\n  stored separately (encrypted on the server for hosted use, or in the OS secure store locally) and never reach\n  the AI app.\nschemes:\n- name: oauth2\n  type: oauth2\n  bearer_methods:\n  - header\n  issuer: https://voipms-mcp.ecliptical.io\n  authorization_endpoint: https://voipms-mcp.ecliptical.io/oauth/authorize\n  token_endpoint: https://voipms-mcp.ecliptical.io/oauth/token\n\
  \  device_authorization_endpoint: https://voipms-mcp.ecliptical.io/oauth/device_authorization\n  registration_endpoint: https://voipms-mcp.ecliptical.io/oauth/register\n  revocation_endpoint: https://voipms-mcp.ecliptical.io/oauth/revoke\n  jwks_uri: https://voipms-mcp.ecliptical.io/oauth/jwks.json\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  - private_key_jwt\n  client_id_metadata_document_supported: true\n  protected_resource_metadata: https://voipms-mcp.ecliptical.io/.well-known/oauth-protected-resource/mcp\n  scopes_ref: scopes/ecliptical-io-scopes.yml\n  evidence: 'POST https://voipms-mcp.ecliptical.io/mcp (initialize) -> 401 {\"error\":\"unauthorized\"}, WWW-Authenticate:\n    Bearer resource_metadata=\"https://voipms-mcp.ecliptical.io/.well-known/oauth-protected-resource/mcp\"'\nsign_in_providers:\n  source:\
  \ https://voipms-mcp.ecliptical.io/privacy\n  providers:\n  - Google\n  - Apple\n  - GitHub\n  - Claude (Anthropic)\n"
source_yaml_url: https://artifacts.apis.io/ecliptical-io/authentication/ecliptical-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Telephony
- VoIP
- SMS
- Voicemail
- Rust
- OAuth
---
