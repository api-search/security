---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Sava Trust Company Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sava Trust Company declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sava Trust Company
provider_slug: sava-trust-company
scheme_count: 1
schemes:
- bearer_methods:
  - header
  code_challenge_methods:
  - S256
  flows:
    authorizationCode:
      authorizationUrl: https://api.savatrustcompany.com/oauth/authorize
      scopes:
        mcp:read: ''
      tokenUrl: https://api.savatrustcompany.com/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.savatrustcompany.com
  jwks_uri: https://api.savatrustcompany.com/.well-known/jwks.json
  name: oauth2
  note: Read from the provider's metadata documents only; none of these endpoints were called.
  registration_endpoint: https://api.savatrustcompany.com/oauth/register
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: sava-trust-company-authentication
source_filename: sava-trust-company-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://api.savatrustcompany.com/.well-known/oauth-authorization-server\nsummary: OAuth 2.0 authorization-code flow with PKCE (S256) and refresh tokens, issued by https://api.savatrustcompany.com, with dynamic client registration; bearer tokens in the Authorization header. Advertised for the MCP resource; no public API documentation describes it further.\nschemes:\n- name: oauth2\n  type: oauth2\n  issuer: https://api.savatrustcompany.com\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.savatrustcompany.com/oauth/authorize\n      tokenUrl: https://api.savatrustcompany.com/oauth/token\n      scopes: {mcp:read: ''}\n  registration_endpoint: https://api.savatrustcompany.com/oauth/register\n  jwks_uri: https://api.savatrustcompany.com/.well-known/jwks.json\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  code_challenge_methods:\
  \ [S256]\n  bearer_methods: [header]\n  note: Read from the provider's metadata documents only; none of these endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/sava-trust-company/authentication/sava-trust-company-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trust
- Fiduciary Services
- Estate Planning
- Wealth Management
- Financial Services
- QSBS
---
