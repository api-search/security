---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Undermind Authentication
name_suffix: Authentication
oauth_flows: []
overview: Undermind declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Undermind
provider_slug: undermind
scheme_count: 1
schemes:
- authorizationUrl: https://api.undermind.ai/o/authorize/
  client_identification:
  - Client ID Metadata Document (CIMD)
  - pre-registered client ID (email support@undermind.ai)
  client_secret_required: false
  connection_expiry: Connections expire after 90 days without a successful token refresh.
  dynamic_client_registration: false
  flow: authorizationCode
  metadata: https://api.undermind.ai/.well-known/oauth-authorization-server
  name: undermind_oauth
  pkce: S256
  protected_resource_metadata: https://mcp.undermind.ai/.well-known/oauth-protected-resource/mcp
  refresh: Refresh tokens rotate on use and let your application obtain new access tokens without another browser sign-in.
  refreshUrl: https://api.undermind.ai/o/token/
  resource_indicator: https://mcp.undermind.ai/mcp
  revocationUrl: https://api.undermind.ai/o/revoke_token/
  scopes:
    mcp: Access to Undermind MCP tools as the authorizing user
  tokenUrl: https://api.undermind.ai/o/token/
  token_lifetime: Access tokens expire after one hour.
  type: oauth2
slug: undermind-authentication
source_filename: undermind-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.undermind.ai/mcp/reference\ndocs: https://www.undermind.ai/mcp/reference\nsummary: OAuth 2.0 authorization code flow with PKCE (S256), user-scoped; single scope mcp. No API keys or service\n  accounts. Access tokens expire after one hour; refresh tokens rotate on use; connections expire after 90 days\n  without a successful token refresh.\nschemes:\n- name: undermind_oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://api.undermind.ai/o/authorize/\n  tokenUrl: https://api.undermind.ai/o/token/\n  refreshUrl: https://api.undermind.ai/o/token/\n  revocationUrl: https://api.undermind.ai/o/revoke_token/\n  scopes:\n    mcp: Access to Undermind MCP tools as the authorizing user\n  resource_indicator: https://mcp.undermind.ai/mcp\n  client_identification:\n  - Client ID Metadata Document (CIMD)\n  - pre-registered client ID (email support@undermind.ai)\n  dynamic_client_registration:\
  \ false\n  client_secret_required: false\n  token_lifetime: Access tokens expire after one hour.\n  refresh: Refresh tokens rotate on use and let your application obtain new access tokens without another browser\n    sign-in.\n  connection_expiry: Connections expire after 90 days without a successful token refresh.\n  metadata: https://api.undermind.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.undermind.ai/.well-known/oauth-protected-resource/mcp\nnon_interactive: After authorization, your application can make requests from a backend or background job without\n  keeping a browser open.\n"
source_yaml_url: https://artifacts.apis.io/undermind/authentication/undermind-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Scientific Literature
- Research
- Academic Search
- MCP
- Agent-Native
- Life Sciences
---
