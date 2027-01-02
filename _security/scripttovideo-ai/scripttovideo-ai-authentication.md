---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Script to Video Authentication
name_suffix: Authentication
oauth_flows: []
overview: Script to Video declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Script to Video
provider_slug: scripttovideo-ai
scheme_count: 2
schemes:
- applies_to: https://scripttovideo.ai/mcp
  bearer_methods:
  - header
  client_registration:
    client_id_metadata_document_supported: true
    dynamic: https://scripttovideo.ai/api/auth/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://scripttovideo.ai/api/auth/mcp/authorize
      refreshUrl: https://scripttovideo.ai/api/auth/mcp/token
      tokenUrl: https://scripttovideo.ai/api/auth/mcp/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  revocation_endpoint: https://scripttovideo.ai/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- id_token_signing_alg:
  - RS256
  name: openIdConnect
  openIdConnectUrl: https://scripttovideo.ai/.well-known/openid-configuration
  type: openIdConnect
slug: scripttovideo-ai-authentication
source_filename: scripttovideo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://scripttovideo.ai/mcp-server\n- https://scripttovideo.ai/.well-known/oauth-authorization-server\n- https://scripttovideo.ai/.well-known/oauth-protected-resource\ndocs: https://scripttovideo.ai/mcp-server\nsummary: The MCP server (the only documented programmatic surface) uses OAuth 2.0 authorization code with PKCE; tokens are audience-bound to https://scripttovideo.ai/mcp. API keys are not offered (\"401 with a key starting sk_ - this site has no API keys\").\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://scripttovideo.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://scripttovideo.ai/api/auth/mcp/authorize\n      tokenUrl: https://scripttovideo.ai/api/auth/mcp/token\n      refreshUrl: https://scripttovideo.ai/api/auth/mcp/token\n  pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  client_registration:\n    dynamic: https://scripttovideo.ai/api/auth/mcp/register\n\
  \    client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  revocation_endpoint: https://scripttovideo.ai/api/auth/mcp/revoke\n  bearer_methods: [header]\n- name: openIdConnect\n  type: openIdConnect\n  openIdConnectUrl: https://scripttovideo.ai/.well-known/openid-configuration\n  id_token_signing_alg: [RS256]\n"
source_yaml_url: https://artifacts.apis.io/scripttovideo-ai/authentication/scripttovideo-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Generation
- Artificial Intelligence
- Narration
- MCP
- Captions
---
