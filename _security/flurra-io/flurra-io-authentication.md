---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flurra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flurra declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Flurra
provider_slug: flurra-io
scheme_count: 2
schemes:
- authorization_endpoint: https://clerk.flurra.io/oauth/authorize
  authorization_response_iss_parameter_supported: true
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  description: OAuth 2.0 authorization code grant with PKCE, used by every MCP client to obtain a bearer token for the Flurra MCP endpoint. Advertised by the protected-resource document at /.well-known/oauth-protected-resource.
  device_authorization_endpoint: https://clerk.flurra.io/oauth/device_authorization
  evidence: GET https://www.flurra.io/.well-known/oauth-protected-resource (200) lists resource, authorization_servers, scopes_supported and bearer_methods_supported.
  grants:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  jwks_uri: https://clerk.flurra.io/.well-known/jwks.json
  pkce: required
  resource: https://www.flurra.io/mcp
  resource_name: Flurra
  revocation_endpoint: https://clerk.flurra.io/oauth/token/revoke
  scheme: oauth2
  scopes:
  - flurra:read
  - flurra:write
  - flurra:generate
  - flurra:voice
  token_endpoint: https://clerk.flurra.io/oauth/token
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
- claims_supported:
  - aud
  - email
  - email_verified
  - exp
  - family_name
  - given_name
  - iat
  - iss
  - name
  - picture
  - preferred_username
  - sub
  description: The Flurra authorization server is also an OpenID Connect provider. The openid, profile, email, public_metadata, private_metadata, and offline_access scopes are offered by the authorization server; Grok's custom connector flow requests email, profile and public/private account metadata alongside flurra:read and flurra:write.
  evidence: GET https://clerk.flurra.io/.well-known/oauth-authorization-server (200) publishes an OpenID Connect-compatible authorization server document.
  id_token_signing_alg_values_supported:
  - RS256
  issuer: https://clerk.flurra.io
  jwks_uri: https://clerk.flurra.io/.well-known/jwks.json
  scheme: openIdConnect
  scopes:
  - openid
  - profile
  - email
  - public_metadata
  - private_metadata
  - offline_access
slug: flurra-io-authentication
source_filename: flurra-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.flurra.io/.well-known/oauth-protected-resource\n- https://clerk.flurra.io/.well-known/oauth-authorization-server\n- https://www.flurra.io/connectors\n- https://www.flurra.io/connectors/guides\ndocs: https://www.flurra.io/connectors\nsummary: >-\n  Flurra exposes its workspace through a single remote Model Context Protocol\n  (MCP) endpoint at https://www.flurra.io/mcp that is gated by OAuth 2.0.\n  Bearer tokens are carried in the Authorization header. Sign-in is delegated\n  to the Flurra authorization server at https://clerk.flurra.io, which is a\n  Clerk-hosted OAuth 2.1/OpenID Connect provider supporting the authorization\n  code flow with PKCE (S256), refresh tokens, and the OAuth 2.0 Device\n  Authorization Grant. No API keys, client secrets, or static tokens are\n  issued to end users; every MCP client (Claude, ChatGPT, Grok, other remote\n  MCP + OAuth clients) completes an interactive sign-in and consent\
  \ flow in\n  the user's own Flurra account.\nschemes:\n- scheme: oauth2\n  description: >-\n    OAuth 2.0 authorization code grant with PKCE, used by every MCP client\n    to obtain a bearer token for the Flurra MCP endpoint. Advertised by the\n    protected-resource document at /.well-known/oauth-protected-resource.\n  grants:\n  - authorization_code\n  - refresh_token\n  - 'urn:ietf:params:oauth:grant-type:device_code'\n  authorization_endpoint: https://clerk.flurra.io/oauth/authorize\n  token_endpoint: https://clerk.flurra.io/oauth/token\n  revocation_endpoint: https://clerk.flurra.io/oauth/token/revoke\n  device_authorization_endpoint: https://clerk.flurra.io/oauth/device_authorization\n  jwks_uri: https://clerk.flurra.io/.well-known/jwks.json\n  pkce: required\n  code_challenge_methods_supported:\n  - S256\n  token_endpoint_auth_methods_supported:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  authorization_response_iss_parameter_supported: true\n  scopes:\n  - flurra:read\n\
  \  - flurra:write\n  - flurra:generate\n  - flurra:voice\n  bearer_methods_supported:\n  - header\n  resource: https://www.flurra.io/mcp\n  resource_name: Flurra\n  evidence: >-\n    GET https://www.flurra.io/.well-known/oauth-protected-resource (200) lists\n    resource, authorization_servers, scopes_supported and bearer_methods_supported.\n- scheme: openIdConnect\n  description: >-\n    The Flurra authorization server is also an OpenID Connect provider. The\n    openid, profile, email, public_metadata, private_metadata, and\n    offline_access scopes are offered by the authorization server; Grok's\n    custom connector flow requests email, profile and public/private account\n    metadata alongside flurra:read and flurra:write.\n  issuer: https://clerk.flurra.io\n  jwks_uri: https://clerk.flurra.io/.well-known/jwks.json\n  id_token_signing_alg_values_supported:\n  - RS256\n  claims_supported:\n  - aud\n  - email\n  - email_verified\n  - exp\n  - family_name\n  - given_name\n  - iat\n\
  \  - iss\n  - name\n  - picture\n  - preferred_username\n  - sub\n  scopes:\n  - openid\n  - profile\n  - email\n  - public_metadata\n  - private_metadata\n  - offline_access\n  evidence: >-\n    GET https://clerk.flurra.io/.well-known/oauth-authorization-server (200)\n    publishes an OpenID Connect-compatible authorization server document.\nservice_documentation: https://clerk.com/docs/oauth/scoped-access\nnotes:\n- >-\n  Flurra does not publish REST or GraphQL API credentials, personal access\n  tokens, or signed webhooks to end users. All programmatic access is via\n  the authenticated MCP endpoint; this is confirmed by the /connectors\n  setup guide (\"No API key or client secret is needed\").\n- >-\n  The MCP endpoint at https://www.flurra.io/mcp returns 401 to anonymous\n  requests (preflight dossier, 2026-12-25) and 403 at the apex\n  https://flurra.io/mcp, consistent with the published OAuth protection.\n"
source_yaml_url: https://artifacts.apis.io/flurra-io/authentication/flurra-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Content Intelligence
- Short-Form Video
- Video Editing
- Social Media
- Content Planning
- Creator Tools
- MCP
- Scripting
---
