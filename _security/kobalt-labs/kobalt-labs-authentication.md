---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Kobalt Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kobalt Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kobalt Labs
provider_slug: kobalt-labs
scheme_count: 1
schemes:
- applies_to: https://api.kobaltlabs.com/mcp
  bearer_methods_supported:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.kobaltlabs.com/mcp/authorize
      refreshUrl: https://api.kobaltlabs.com/mcp/token
      scopes:
        marketing: Only scope advertised in scopes_supported (no description published)
      tokenUrl: https://api.kobaltlabs.com/mcp/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://api.kobaltlabs.com/mcp
  name: mcp-oauth2
  pkce:
    code_challenge_methods_supported:
    - S256
  registration_endpoint: https://api.kobaltlabs.com/mcp/register
  response_types_supported:
  - code
  revocation_endpoint: https://api.kobaltlabs.com/mcp/revoke
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: kobalt-labs-authentication
source_filename: kobalt-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource:\n- https://api.kobaltlabs.com/.well-known/oauth-protected-resource/mcp\n- https://api.kobaltlabs.com/.well-known/oauth-authorization-server\nnote: Kobalt Labs publishes no API documentation. This profile is read from the two OAuth discovery documents served by the MCP endpoint (both HTTP 200 on 2026-12-22, GET only). No token, registration or authorization endpoint was called. The MCP endpoint itself answers 401 without a token.\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: https://api.kobaltlabs.com/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.kobaltlabs.com/mcp/authorize\n      tokenUrl: https://api.kobaltlabs.com/mcp/token\n      refreshUrl: https://api.kobaltlabs.com/mcp/token\n      scopes:\n        marketing: Only scope advertised in scopes_supported (no description published)\n  issuer: https://api.kobaltlabs.com/mcp\n  registration_endpoint: https://api.kobaltlabs.com/mcp/register\n\
  \  revocation_endpoint: https://api.kobaltlabs.com/mcp/revoke\n  grant_types_supported: [authorization_code, refresh_token]\n  response_types_supported: [code]\n  pkce: {code_challenge_methods_supported: [S256]}\n  token_endpoint_auth_methods_supported: [client_secret_post, client_secret_basic]\n  bearer_methods_supported: [header]\n"
source_yaml_url: https://artifacts.apis.io/kobalt-labs/authentication/kobalt-labs-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Compliance
- Risk Management
- Third-Party Risk Management
- Fintech
- Banking
- Artificial Intelligence
- Vendor Management
---
