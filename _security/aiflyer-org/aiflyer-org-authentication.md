---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AIFlyer.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIFlyer.org declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AIFlyer.org
provider_slug: aiflyer-org
scheme_count: 1
schemes:
- applies_to: https://aiflyer.org/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://aiflyer.org/api/auth/mcp/authorize
      refreshUrl: https://aiflyer.org/api/auth/mcp/token
      scopes:
        email: ''
        offline_access: ''
        openid: ''
        profile: ''
      tokenUrl: https://aiflyer.org/api/auth/mcp/token
  grant_types:
  - authorization_code
  - refresh_token
  jwks_uri: https://aiflyer.org/api/auth/mcp/jwks
  name: oauth2
  pkce: S256
  registration_endpoint: https://aiflyer.org/api/auth/mcp/register
  revocation_endpoint: https://aiflyer.org/api/auth/mcp/revoke
  scheme: bearer
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: aiflyer-org-authentication
source_filename: aiflyer-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aiflyer.org/.well-known/oauth-authorization-server (HTTP 200), https://aiflyer.org/.well-known/oauth-protected-resource\n  (HTTP 200), https://aiflyer.org/mcp-server\ndocs: https://aiflyer.org/mcp-server\nsummary: The only programmatic surface is the remote MCP server at https://aiflyer.org/mcp, protected by OAuth 2.1\n  (authorization code with PKCE S256). Clients register via dynamic client registration or a Client ID Metadata\n  Document; tokens are bearer tokens in the Authorization header, audience-bound to https://aiflyer.org/mcp and\n  revocable by the user. No API keys are documented.\nschemes:\n- name: oauth2\n  type: oauth2\n  scheme: bearer\n  applies_to: https://aiflyer.org/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aiflyer.org/api/auth/mcp/authorize\n      tokenUrl: https://aiflyer.org/api/auth/mcp/token\n      refreshUrl: https://aiflyer.org/api/auth/mcp/token\n      scopes:\n\
  \        openid: ''\n        profile: ''\n        email: ''\n        offline_access: ''\n  pkce: S256\n  registration_endpoint: https://aiflyer.org/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://aiflyer.org/api/auth/mcp/revoke\n  jwks_uri: https://aiflyer.org/api/auth/mcp/jwks\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  bearer_methods:\n  - header\n  grant_types:\n  - authorization_code\n  - refresh_token\n"
source_yaml_url: https://artifacts.apis.io/aiflyer-org/authentication/aiflyer-org-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Flyers
- Design
- Generative AI
- Printing
- MCP
- Image Generation
- Marketing
---
