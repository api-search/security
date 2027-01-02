---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Peachblue Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peachblue declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Peachblue
provider_slug: peachblue-io
scheme_count: 1
schemes:
- applies_to: https://app.peachblue.io/api/mcp/mcp
  bearer_methods:
  - header
  evidence: https://app.peachblue.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://app.peachblue.io/authorize
      refreshUrl: https://app.peachblue.io/token
      tokenUrl: https://app.peachblue.io/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - plain
  - S256
  registration_endpoint: https://app.peachblue.io/register
  revocation_endpoint: https://app.peachblue.io/token
  scopes: none published (authorization server metadata carries no scopes_supported)
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: peachblue-io-authentication
source_filename: peachblue-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://peachblue.io/docs/mcp\n- https://app.peachblue.io/.well-known/oauth-protected-resource/api/mcp/mcp\n- https://app.peachblue.io/.well-known/oauth-authorization-server\ndocs: https://peachblue.io/docs/mcp\nsummary: The only developer surface, the remote MCP server, is an OAuth-protected resource. Clients discover the authorization server through RFC 9728 protected-resource metadata, register dynamically, and sign in with a Peachblue account; the docs state there are no API keys to manage.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.peachblue.io/api/mcp/mcp\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.peachblue.io/authorize\n      tokenUrl: https://app.peachblue.io/token\n      refreshUrl: https://app.peachblue.io/token\n  grant_types: [authorization_code, refresh_token]\n  pkce: [plain, S256]\n  registration_endpoint: https://app.peachblue.io/register\n\
  \  revocation_endpoint: https://app.peachblue.io/token\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  scopes: none published (authorization server metadata carries no scopes_supported)\n  evidence: https://app.peachblue.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/peachblue-io/authentication/peachblue-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Creative Analytics
- Marketing
- MCP
- Artificial Intelligence
- Ad Performance
---
