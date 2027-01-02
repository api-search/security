---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GigapixelAI.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: GigapixelAI.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GigapixelAI.io
provider_slug: gigapixelai-io
scheme_count: 1
schemes:
- applies_to: https://gigapixelai.io/mcp
  bearer_methods:
  - header
  challenge: 'WWW-Authenticate: Bearer resource_metadata="https://gigapixelai.io/.well-known/oauth-protected-resource", scope="openid profile email" (observed on an anonymous tools/list, HTTP 401)'
  client_registration:
  - client_id_metadata_document
  - dynamic_client_registration
  discovery:
    authorization_server_metadata: https://gigapixelai.io/.well-known/oauth-authorization-server
    protected_resource_metadata: https://gigapixelai.io/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://gigapixelai.io/api/auth/mcp/authorize
      refreshUrl: https://gigapixelai.io/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://gigapixelai.io/api/auth/mcp/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://gigapixelai.io/api/auth/mcp/register
  revocation_endpoint: https://gigapixelai.io/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: gigapixelai-io-authentication
source_filename: gigapixelai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gigapixelai.io/mcp-server\n- https://gigapixelai.io/.well-known/oauth-protected-resource\n- https://gigapixelai.io/.well-known/oauth-authorization-server\ndocs: https://gigapixelai.io/mcp-server\nsummary: The only programmatic surface is the remote MCP server at https://gigapixelai.io/mcp, protected by OAuth 2.1 (authorization code + PKCE S256). There are no API keys; the user signs in to their GigapixelAI.io account once and approves the client on a consent page. Tokens are audience-bound to https://gigapixelai.io/mcp, refresh automatically and can be revoked under Settings -> Connected apps.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://gigapixelai.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://gigapixelai.io/api/auth/mcp/authorize\n      tokenUrl: https://gigapixelai.io/api/auth/mcp/token\n      refreshUrl: https://gigapixelai.io/api/auth/mcp/token\n      scopes: [openid,\
  \ profile, email, offline_access]\n  pkce: S256\n  client_registration: [client_id_metadata_document, dynamic_client_registration]\n  registration_endpoint: https://gigapixelai.io/api/auth/mcp/register\n  revocation_endpoint: https://gigapixelai.io/api/auth/mcp/revoke\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  bearer_methods: [header]\n  discovery:\n    protected_resource_metadata: https://gigapixelai.io/.well-known/oauth-protected-resource\n    authorization_server_metadata: https://gigapixelai.io/.well-known/oauth-authorization-server\n  challenge: 'WWW-Authenticate: Bearer resource_metadata=\"https://gigapixelai.io/.well-known/oauth-protected-resource\", scope=\"openid profile email\" (observed on an anonymous tools/list, HTTP 401)'\nnote: Endpoint URLs are read from the provider's published authorization-server metadata; none of the authorization, token, registration or account endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/gigapixelai-io/authentication/gigapixelai-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Image Processing
- Image Upscaling
- Artificial Intelligence
- MCP
- Photography
- OAuth
---
