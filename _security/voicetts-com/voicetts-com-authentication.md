---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VoiceTTS.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: VoiceTTS.com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VoiceTTS.com
provider_slug: voicetts-com
scheme_count: 2
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://voicetts.com/api/auth/mcp/authorize
      refreshUrl: https://voicetts.com/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://voicetts.com/api/auth/mcp/token
  name: VoiceTTS OAuth
  note: 'Docs say the token is "scoped to https://voicetts.com/mcp alone; the token renews itself, and Settings lets you revoke it at any time." and "401 when you send an sk_ key: VoiceTTS.com uses OAuth only."'
  pkce: S256
  registration_endpoint: https://voicetts.com/api/auth/mcp/register
  resource: https://voicetts.com/mcp
  revocation_endpoint: https://voicetts.com/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- name: OpenID Connect
  openIdConnectUrl: https://voicetts.com/.well-known/openid-configuration
  type: openIdConnect
slug: voicetts-com-authentication
source_filename: voicetts-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://voicetts.com/mcp-server.md\n- https://voicetts.com/.well-known/oauth-authorization-server\n- https://voicetts.com/.well-known/oauth-protected-resource\ndocs: https://voicetts.com/mcp-server\nsummary: OAuth 2.1 only (authorization code + PKCE S256, dynamic client registration, refresh tokens) for the MCP server at https://voicetts.com/mcp; no API keys.\nschemes:\n- name: VoiceTTS OAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://voicetts.com/api/auth/mcp/authorize\n      tokenUrl: https://voicetts.com/api/auth/mcp/token\n      refreshUrl: https://voicetts.com/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration_endpoint: https://voicetts.com/api/auth/mcp/register\n  revocation_endpoint: https://voicetts.com/api/auth/mcp/revoke\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic,\
  \ client_secret_post, none]\n  bearer_methods: [header]\n  resource: https://voicetts.com/mcp\n  note: 'Docs say the token is \"scoped to https://voicetts.com/mcp alone; the token renews itself, and Settings lets you revoke it at any time.\" and \"401 when you send an sk_ key: VoiceTTS.com uses OAuth only.\"' \n- name: OpenID Connect\n  type: openIdConnect\n  openIdConnectUrl: https://voicetts.com/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/voicetts-com/authentication/voicetts-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Text-to-Speech
- Voice
- Artificial Intelligence
- MCP
- Audio
- Speech Synthesis
---
