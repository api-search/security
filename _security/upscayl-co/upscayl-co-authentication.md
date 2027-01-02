---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: upscayl.co Authentication
name_suffix: Authentication
oauth_flows: []
overview: upscayl.co declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: upscayl.co
provider_slug: upscayl-co
scheme_count: 1
schemes:
- applies_to: https://upscayl.co/mcp
  authorization_url: https://upscayl.co/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence: The client registers (with a Client ID Metadata Document or dynamic registration) and starts a PKCE sign-in. ... The client receives a token scoped to https://upscayl.co/mcp alone; it refreshes by itself and you can revoke it any time.
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://upscayl.co
  jwks_uri: https://upscayl.co/api/auth/mcp/jwks
  name: upscayl-oauth
  note: Endpoints read from the published RFC 8414 / OIDC discovery documents only; none of them were called.
  pkce: S256
  registration_url: https://upscayl.co/api/auth/mcp/register
  revocation_url: https://upscayl.co/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://upscayl.co/api/auth/mcp/token
  type: oauth2
slug: upscayl-co-authentication
source_filename: upscayl-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://upscayl.co/mcp-server\n- https://upscayl.co/.well-known/oauth-protected-resource\n- https://upscayl.co/.well-known/oauth-authorization-server\ndocs: https://upscayl.co/mcp-server\nsummary: The only machine surface is the remote MCP server at https://upscayl.co/mcp, protected by OAuth\n  2.1 authorization code with PKCE (S256) against upscayl.co's own authorization server. Clients register\n  with a Client ID Metadata Document or dynamic client registration, the user signs in and approves the\n  client on a consent screen, and the token is scoped to https://upscayl.co/mcp alone and refreshable and\n  revocable. No API keys are documented.\nschemes:\n- name: upscayl-oauth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://upscayl.co\n  authorization_url: https://upscayl.co/api/auth/mcp/authorize\n  token_url: https://upscayl.co/api/auth/mcp/token\n  registration_url: https://upscayl.co/api/auth/mcp/register\n\
  \  revocation_url: https://upscayl.co/api/auth/mcp/revoke\n  jwks_uri: https://upscayl.co/api/auth/mcp/jwks\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  applies_to: https://upscayl.co/mcp\n  evidence: 'The client registers (with a Client ID Metadata Document or dynamic registration) and starts\n    a PKCE sign-in. ... The client receives a token scoped to https://upscayl.co/mcp alone; it refreshes\n    by itself and you can revoke it any time.'\n  note: Endpoints read from the published RFC 8414 / OIDC discovery documents only; none of them were called.\n"
source_yaml_url: https://artifacts.apis.io/upscayl-co/authentication/upscayl-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Image Processing
- Image Upscaling
- Artificial Intelligence
- MCP
- OAuth
---
