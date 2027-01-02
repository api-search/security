---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AppLander Authentication
name_suffix: Authentication
oauth_flows: []
overview: AppLander declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AppLander
provider_slug: applander-io
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://applander.io/oauth/authorize
      refreshUrl: https://applander.io/oauth/token
      scopes:
        mcp: Access to the AppLander MCP server
      tokenUrl: https://applander.io/oauth/token
  name: mcp-oauth2
  pkce: S256
  registration_endpoint: https://applander.io/oauth/register
  revocation_endpoint: https://applander.io/oauth/revoke
  source: https://applander.io/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  token_lifetime: Access tokens expire after an hour and refresh automatically. Refresh tokens rotate on use
  type: oauth2
- in: unknown
  name: rest-api-key
  note: 'Pricing FAQ: "API keys are generated in your dashboard." Header name not published.'
  source: https://applander.io/plans
  type: apiKey
slug: applander-io-authentication
source_filename: applander-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://applander.io/mcp\ndocs: https://applander.io/mcp\nsummary: The MCP server uses OAuth 2.1 (authorization code with PKCE, dynamic client registration, public clients with no client secret). AppLander also offers a REST API on Pro plans authenticated with\n  API keys generated in the dashboard; its reference is not publicly documented.\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://applander.io/oauth/authorize\n      tokenUrl: https://applander.io/oauth/token\n      refreshUrl: https://applander.io/oauth/token\n      scopes:\n        mcp: Access to the AppLander MCP server\n  registration_endpoint: https://applander.io/oauth/register\n  revocation_endpoint: https://applander.io/oauth/revoke\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  token_lifetime: Access tokens expire after an hour and refresh automatically. Refresh tokens rotate on use\n\
  \  source: https://applander.io/.well-known/oauth-authorization-server\n- name: rest-api-key\n  type: apiKey\n  in: unknown\n  note: 'Pricing FAQ: \"API keys are generated in your dashboard.\" Header name not published.'\n  source: https://applander.io/plans\n"
source_yaml_url: https://artifacts.apis.io/applander-io/authentication/applander-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Mobile App
- App Store
- Landing Pages
- Privacy Policy
- Legal Documents
- MCP
- Status Pages
- Customer Service
---
