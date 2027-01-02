---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Throxy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Throxy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Throxy
provider_slug: throxy
scheme_count: 1
schemes:
- applies_to: https://calendar.throxy.com/api/mcp
  authorization_endpoint: https://calendar.throxy.com/api/auth/oauth2/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  introspection_endpoint: https://calendar.throxy.com/api/auth/oauth2/introspect
  issuer: https://calendar.throxy.com/api/auth
  name: oauth2
  pkce: S256
  revocation_endpoint: https://calendar.throxy.com/api/auth/oauth2/revoke
  token_endpoint: https://calendar.throxy.com/api/auth/oauth2/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: throxy-authentication
source_filename: throxy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://calendar.throxy.com/.well-known/oauth-protected-resource\n- https://calendar.throxy.com/.well-known/oauth-authorization-server/api/auth\nname: Throxy Calendar authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://calendar.throxy.com/api/auth\n  authorization_endpoint: https://calendar.throxy.com/api/auth/oauth2/authorize\n  token_endpoint: https://calendar.throxy.com/api/auth/oauth2/token\n  introspection_endpoint: https://calendar.throxy.com/api/auth/oauth2/introspect\n  revocation_endpoint: https://calendar.throxy.com/api/auth/oauth2/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  client_id_metadata_document_supported: true\n  dpop_signing_alg_values_supported:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  bearer_methods:\n\
  \  - header\n  applies_to: https://calendar.throxy.com/api/mcp\nsummary: The Throxy Calendar MCP server accepts OAuth 2.0 bearer tokens (authorization code + PKCE S256, refresh tokens, DPoP supported) issued by its own authorization server; endpoints read from the published metadata, none were called.\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/throxy/authentication/throxy-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sales
- Outbound Sales
- Lead Generation
- Meeting Booking
- Calendar
- MCP
---
