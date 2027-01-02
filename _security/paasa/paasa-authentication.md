---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Paasa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paasa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Paasa
provider_slug: paasa
scheme_count: 1
schemes:
- applies_to: https://mcp.paasa.com
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://web.paasa.com/oauth/authorize
      refreshUrl: https://api.paasa.com/api/oauth/token
      scopes:
        portfolio:read: Read-only access to the signed-in account's portfolio, net worth, holdings and watchlist.
      tokenUrl: https://api.paasa.com/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_endpoint: https://api.paasa.com/api/oauth/register
  revocation_endpoint: https://api.paasa.com/api/oauth/revoke
  token_endpoint_auth_methods:
  - none
  token_lifetimes:
    access_token: Access tokens expire after 1 hour.
    grant: each authorization (grant) lasts at most 90 days
    refresh_token: Refresh tokens are valid for 7 days
  type: oauth2
slug: paasa-authentication
source_filename: paasa-authentication.yml
source_heading: Authentication Profile
source_url: https://api.paasa.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://api.paasa.com/.well-known/oauth-authorization-server\nsources:\n- https://api.paasa.com/.well-known/oauth-authorization-server\n- https://mcp.paasa.com/.well-known/oauth-protected-resource\n- https://paasa.com/privacy-policy#mcp-ai-agents\ndocs: https://paasa.com/help-center/agentic/how-do-i-connect-an-ai-agent-to-paasa\nsummary: The Paasa MCP server (https://mcp.paasa.com) is an OAuth 2.0 protected resource (RFC 9728) whose authorization server is https://api.paasa.com (RFC 8414 metadata). Public clients use the authorization-code grant with PKCE S256 and no client secret, and can register dynamically. The only scope is portfolio:read. Per the privacy policy, access tokens expire after 1 hour, refresh tokens are valid for 7 days, and each grant lasts at most 90 days. Endpoints were read from the metadata documents only; none were called.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.paasa.com\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://web.paasa.com/oauth/authorize\n      tokenUrl: https://api.paasa.com/api/oauth/token\n      refreshUrl: https://api.paasa.com/api/oauth/token\n      scopes:\n        portfolio:read: Read-only access to the signed-in account's portfolio, net worth, holdings and watchlist.\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  registration_endpoint: https://api.paasa.com/api/oauth/register\n  revocation_endpoint: https://api.paasa.com/api/oauth/revoke\n  bearer_methods: [header]\n  token_lifetimes:\n    access_token: Access tokens expire after 1 hour.\n    refresh_token: Refresh tokens are valid for 7 days\n    grant: each authorization (grant) lasts at most 90 days\n"
source_yaml_url: https://artifacts.apis.io/paasa/authentication/paasa-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Global Investing
- Indian Residents
- Stocks
- ETFs
- UCITS
- Brokerage
- Wealth Management
- MCP
- Fintech
---
