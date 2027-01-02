---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: EasyDiagram Authentication
name_suffix: Authentication
oauth_flows: []
overview: EasyDiagram declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EasyDiagram
provider_slug: easydiagram-io
scheme_count: 1
schemes:
- applies_to: https://app.easydiagram.io/mcp
  authorization_endpoint: https://app.easydiagram.io/api/auth/oauth2/authorize
  bearer_methods:
  - header
  dpop_signing_algs:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  introspection_endpoint: https://app.easydiagram.io/api/auth/oauth2/introspect
  issuer: https://app.easydiagram.io/api/auth
  jwks_uri: https://app.easydiagram.io/api/auth/jwks
  name: oauth2
  note: 'Endpoints read from published metadata only; none were called. Docs: "Your client uses OAuth access tokens. Keep tokens out of prompts, repositories, and shared configuration files." Access is revocable in Settings -> MCP -> Connected agents.'
  pkce:
  - S256
  registration_endpoint: https://app.easydiagram.io/api/auth/oauth2/register
  revocation_endpoint: https://app.easydiagram.io/api/auth/oauth2/revoke
  scopes:
  - diagrams:read
  - diagrams:write
  - comments:write
  - offline_access
  token_endpoint: https://app.easydiagram.io/api/auth/oauth2/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: easydiagram-io-authentication
source_filename: easydiagram-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.easydiagram.io/.well-known/oauth-authorization-server; https://app.easydiagram.io/.well-known/oauth-protected-resource; POST https://app.easydiagram.io/mcp 401 challenge; https://docs.easydiagram.io/integrations/mcp/\ndocs: https://docs.easydiagram.io/integrations/mcp/\nsummary: The only programmatic surface is the remote MCP server, protected by OAuth 2.0 (authorization code + PKCE S256, dynamic client registration, optional DPoP). The connection is bound to the team\n  chosen at sign-in. People sign in to the app with GitHub or Google.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.easydiagram.io/mcp\n  issuer: https://app.easydiagram.io/api/auth\n  authorization_endpoint: https://app.easydiagram.io/api/auth/oauth2/authorize\n  token_endpoint: https://app.easydiagram.io/api/auth/oauth2/token\n  registration_endpoint: https://app.easydiagram.io/api/auth/oauth2/register\n  jwks_uri: https://app.easydiagram.io/api/auth/jwks\n\
  \  introspection_endpoint: https://app.easydiagram.io/api/auth/oauth2/introspect\n  revocation_endpoint: https://app.easydiagram.io/api/auth/oauth2/revoke\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  bearer_methods:\n  - header\n  dpop_signing_algs:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  scopes:\n  - diagrams:read\n  - diagrams:write\n  - comments:write\n  - offline_access\n  note: 'Endpoints read from published metadata only; none were called. Docs: \"Your client uses OAuth access tokens. Keep tokens out of prompts, repositories, and shared configuration files.\" Access is\n    revocable in Settings -> MCP -> Connected agents.'\nhuman_sign_in:\n- GitHub\n- Google\n"
source_yaml_url: https://artifacts.apis.io/easydiagram-io/authentication/easydiagram-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Diagramming
- Architecture Diagrams
- MCP
- AI Agents
- Diagrams as Code
- Developer Tools
- Collaboration
---
