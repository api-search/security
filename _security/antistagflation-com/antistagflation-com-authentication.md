---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AntiStagFlation Authentication
name_suffix: Authentication
oauth_flows: []
overview: AntiStagFlation declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AntiStagFlation
provider_slug: antistagflation-com
scheme_count: 3
schemes:
- description: Keys start with asf_ and are issued only at https://account.antistagflation.com; scope "shop" required for shopping tools, "products"/"shelf" for data-lookup tools.
  issued_at: https://account.antistagflation.com
  key_prefix: asf_
  name: apiKeyBearer
  scheme: bearer
  type: http
- dynamic_client_registration: https://account.antistagflation.com/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://account.antistagflation.com/oauth/authorize
      refreshUrl: https://account.antistagflation.com/oauth/token
      scopes:
        shop: 'Shopping tools: carts and orders on the customer''s own account'
      tokenUrl: https://account.antistagflation.com/oauth/token
  metadata: https://account.antistagflation.com/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://shop.antistagflation.com/.well-known/oauth-protected-resource
  revocation: https://account.antistagflation.com/oauth/revoke
  token_lifetime: access token valid 24 hours; rotating refresh token 90 days
  type: oauth2
- description: With no Authorization header the server answers initialize, ping and tools/list, and allows shop_search with at most 5 results per call.
  name: anonymous
  type: none
slug: antistagflation-com-authentication
source_filename: antistagflation-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://shop.antistagflation.com/llms-full.txt\ndocs: https://shop.antistagflation.com/developers\nsummary: MCP endpoint accepts an asf_-prefixed API key or an OAuth 2.0 access token as a Bearer token; initialize, tools/list\n  and a limited shop_search work anonymously.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  key_prefix: asf_\n  issued_at: https://account.antistagflation.com\n  description: Keys start with asf_ and are issued only at https://account.antistagflation.com; scope \"shop\" required for\n    shopping tools, \"products\"/\"shelf\" for data-lookup tools.\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://account.antistagflation.com/oauth/authorize\n      tokenUrl: https://account.antistagflation.com/oauth/token\n      refreshUrl: https://account.antistagflation.com/oauth/token\n      scopes:\n        shop: 'Shopping tools: carts and orders\
  \ on the customer''s own account'\n  pkce: S256\n  dynamic_client_registration: https://account.antistagflation.com/oauth/register\n  revocation: https://account.antistagflation.com/oauth/revoke\n  token_lifetime: access token valid 24 hours; rotating refresh token 90 days\n  metadata: https://account.antistagflation.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://shop.antistagflation.com/.well-known/oauth-protected-resource\n- name: anonymous\n  type: none\n  description: With no Authorization header the server answers initialize, ping and tools/list, and allows shop_search with\n    at most 5 results per call.\n"
source_yaml_url: https://artifacts.apis.io/antistagflation-com/authentication/antistagflation-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- E-Commerce
- Groceries
- Retail
- MCP
- AI Agents
- Agentic Commerce
- Shopping
---
