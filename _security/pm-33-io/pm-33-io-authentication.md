---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DeepWind Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeepWind declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DeepWind
provider_slug: pm-33-io
scheme_count: 2
schemes:
- authorizationUrl: https://app.deepwind.ai/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  jwks_uri: https://app.deepwind.ai/.well-known/jwks.json
  name: oauth2
  pkce:
  - S256
  registrationUrl: https://app.deepwind.ai/oauth/register
  revocationUrl: https://app.deepwind.ai/oauth/revoke
  scopes: scopes/pm-33-io-scopes.yml
  tokenUrl: https://app.deepwind.ai/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: PM33 API key with 'mcp:enabled' scope (alternative to OAuth). Generate at PM33 Settings > Developer > API Keys.
  header: x-api-key
  in: header
  name: apiKey
  type: apiKey
slug: pm-33-io-authentication
source_filename: pm-33-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.deepwind.ai/.well-known/oauth-authorization-server\n- https://registry.modelcontextprotocol.io/v0/servers?search=pm-33\n- https://github.com/DeepWindAI/harness/blob/HEAD/docs/mcp-security.md\nsummary: The DeepWind (formerly PM33) MCP server accepts an OAuth 2.0 Bearer token (authorization code + PKCE S256,\n  public clients, dynamic client registration) or an API key in the x-api-key header carrying the mcp:enabled scope.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorizationUrl: https://app.deepwind.ai/oauth/authorize\n  tokenUrl: https://app.deepwind.ai/oauth/token\n  revocationUrl: https://app.deepwind.ai/oauth/revoke\n  registrationUrl: https://app.deepwind.ai/oauth/register\n  jwks_uri: https://app.deepwind.ai/.well-known/jwks.json\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  bearer_methods:\n  -\
  \ header\n  scopes: scopes/pm-33-io-scopes.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: PM33 API key with 'mcp:enabled' scope (alternative to OAuth). Generate at PM33 Settings > Developer\n    > API Keys.\n"
source_yaml_url: https://artifacts.apis.io/pm-33-io/authentication/pm-33-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Product Management
- Artificial Intelligence
- MCP
- Roadmapping
- Prioritization
- Forecasting
- Agents
---
