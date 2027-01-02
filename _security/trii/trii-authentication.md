---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: trii Authentication
name_suffix: Authentication
oauth_flows: []
overview: trii declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: trii
provider_slug: trii
scheme_count: 1
schemes:
- applies_to: https://mcp.trii.ws/mcp
  authorization_endpoint: https://connect.trii.ws/oauth2/authorize
  authorization_response_iss_parameter_supported: true
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://connect.trii.ws
  jwks_uri: https://connect.trii.ws/.well-known/jwks.json
  name: trii OAuth 2.0
  pkce:
  - S256
  response_types:
  - code
  revocation_endpoint: https://connect.trii.ws/oauth2/revoke
  scopes_ref: scopes/trii-scopes.yml
  signing_algs:
  - RS256
  - PS256
  - ES256
  token_endpoint: https://connect.trii.ws/oauth2/token
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  type: oauth2
slug: trii-authentication
source_filename: trii-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://connect.trii.ws/.well-known/oauth-authorization-server (HTTP 200), https://mcp.trii.ws/.well-known/oauth-protected-resource (HTTP 200), 401 challenge from https://mcp.trii.ws/mcp\ndocs: https://trii.co/mcp\nsummary: The trii MCP server is an OAuth 2.0 protected resource. Clients use the authorization code grant with PKCE (S256) against connect.trii.ws; public clients (token_endpoint_auth_method none) and private_key_jwt are supported, as are client ID metadata documents, so MCP clients need no pre-registration. Tokens are sent as Bearer in the Authorization header.\nschemes:\n- name: trii OAuth 2.0\n  type: oauth2\n  applies_to: https://mcp.trii.ws/mcp\n  issuer: https://connect.trii.ws\n  authorization_endpoint: https://connect.trii.ws/oauth2/authorize\n  token_endpoint: https://connect.trii.ws/oauth2/token\n  revocation_endpoint: https://connect.trii.ws/oauth2/revoke\n  jwks_uri: https://connect.trii.ws/.well-known/jwks.json\n\
  \  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n  pkce: [S256]\n  token_endpoint_auth_methods: [none, private_key_jwt]\n  signing_algs: [RS256, PS256, ES256]\n  authorization_response_iss_parameter_supported: true\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  scopes_ref: scopes/trii-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/trii/authentication/trii-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Investing
- Brokerage
- Stocks
- MCP
- OAuth
- Colombia
---
