---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: BrandLife Authentication
name_suffix: Authentication
oauth_flows: []
overview: BrandLife declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BrandLife
provider_slug: brandlife-io
scheme_count: 1
schemes:
- applies_to: https://app.brandlife.io/api/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://app.brandlife.io/api/mcp/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.brandlife.io/api/mcp/oauth/authorize
      refreshUrl: https://app.brandlife.io/api/mcp/oauth/token
      scopes:
        email: Email address of the signed-in user
        openid: OpenID Connect sign-in
      tokenUrl: https://app.brandlife.io/api/mcp/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.brandlife.io
  name: BrandLife MCP OAuth
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: brandlife-io-authentication
source_filename: brandlife-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: BrandLife authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://app.brandlife.io/.well-known/oauth-authorization-server\ndocs: https://www.brandlife.io/help-center-categories/authentication\nschemes:\n  - name: BrandLife MCP OAuth\n    type: oauth2\n    applies_to: https://app.brandlife.io/api/mcp\n    flows:\n      authorizationCode:\n        authorizationUrl: https://app.brandlife.io/api/mcp/oauth/authorize\n        tokenUrl: https://app.brandlife.io/api/mcp/oauth/token\n        refreshUrl: https://app.brandlife.io/api/mcp/oauth/token\n        scopes:\n          openid: OpenID Connect sign-in\n          email: Email address of the signed-in user\n    pkce: S256\n    grant_types: [authorization_code, refresh_token]\n    token_endpoint_auth_methods: [none]\n    dynamic_client_registration: https://app.brandlife.io/api/mcp/oauth/register\n    bearer_methods: [header]\n    issuer: https://app.brandlife.io\nsummary: >-\n  The only machine surface BrandLife\
  \ advertises is its remote MCP server, protected by OAuth 2.x authorization code with\n  PKCE (S256), public clients (token_endpoint_auth_methods none) and dynamic client registration, discovered through\n  RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata. The help-center authentication pages\n  cover end-user login and two-factor authentication for the web app, not API credentials.\nevidence:\n  - url: https://app.brandlife.io/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://app.brandlife.io/.well-known/oauth-authorization-server\n    status: 200\n"
source_yaml_url: https://artifacts.apis.io/brandlife-io/authentication/brandlife-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Digital Asset Management
- Brand Management
- Marketing
- Artificial Intelligence
- MCP
---
