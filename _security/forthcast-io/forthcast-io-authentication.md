---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Forthcast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Forthcast declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Forthcast
provider_slug: forthcast-io
scheme_count: 2
schemes:
- applies_to: https://app.forthcast.io/mcp (live Shopify store tools)
  bearer_methods:
  - header
  discovery:
    authorization_server: https://app.forthcast.io/.well-known/oauth-authorization-server
    protected_resource: https://app.forthcast.io/.well-known/oauth-protected-resource
  dynamic_client_registration: https://app.forthcast.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.forthcast.io/authorize
      scopes:
        inventory:read: Read-only access to the merchant's Forthcast/Shopify inventory planning data
      tokenUrl: https://app.forthcast.io/token
  grant_types:
  - authorization_code
  - refresh_token
  name: mcp-oauth2
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: Public inventory planning calculator tools on the MCP connector (no sign-in required per llms.txt)
  name: none
  type: none
slug: forthcast-io-authentication
source_filename: forthcast-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.forthcast.io/.well-known/oauth-protected-resource\ndocs: https://www.forthcast.io/llms.txt\nname: Forthcast authentication\nnote: Forthcast publishes no REST/OpenAPI contract. Its only machine surface is the remote MCP connector at\n  https://app.forthcast.io/mcp. Per llms.txt, five public inventory planning calculators need no sign-in and\n  six read-only live Shopify store tools require OAuth. Values below were read from the published RFC 9728\n  protected-resource metadata and RFC 8414 authorization-server metadata (GET only); no token, register or\n  authorize endpoint was called.\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: https://app.forthcast.io/mcp (live Shopify store tools)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.forthcast.io/authorize\n      tokenUrl: https://app.forthcast.io/token\n      scopes:\n        inventory:read: Read-only access to the merchant's Forthcast/Shopify\
  \ inventory planning data\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  dynamic_client_registration: https://app.forthcast.io/register\n  bearer_methods: [header]\n  discovery:\n    protected_resource: https://app.forthcast.io/.well-known/oauth-protected-resource\n    authorization_server: https://app.forthcast.io/.well-known/oauth-authorization-server\n- name: none\n  type: none\n  applies_to: Public inventory planning calculator tools on the MCP connector (no sign-in required per llms.txt)\n"
source_yaml_url: https://artifacts.apis.io/forthcast-io/authentication/forthcast-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Inventory Management
- Demand Forecasting
- Shopify
- E-Commerce
- Purchase Orders
- Model Context Protocol
---
