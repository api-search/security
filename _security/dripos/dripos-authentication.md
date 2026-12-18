---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dripos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dripos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dripos
provider_slug: dripos
scheme_count: 1
schemes:
- applies_to: https://mcp.dripos.com/mcp
  bearer_methods:
  - header
  binding: One company per connection; permissions re-checked on every request (cache up to one minute).
  evidence:
  - status: 200
    url: https://mcp.dripos.com/.well-known/oauth-protected-resource
  - status: 200
    url: https://auth.dripos.com/.well-known/oauth-authorization-server
  - status: 200
    url: https://support.dripos.com/integrations/dripos-mcp-privacy
  flows:
    authorizationCode:
      dynamic_client_registration: https://auth.dripos.com/oauth/register
      grant_types:
      - authorization_code
      - refresh_token
      issuer: https://auth.dripos.com
      pkce: S256
      scopes:
      - reports:read
      - offline_access
      token_endpoint_auth_methods:
      - client_secret_post
      - none
  name: Dripos MCP OAuth
  token_lifetimes:
    access_token: 1 hour, then they expire
    authorization_code: 10 minutes, and codes are single use
    refresh_grant: until you disconnect, or 7 days idle, or 30 days total, whichever comes first
  type: oauth2
  user_sign_in: Enter the phone number or email on your Dripos account, enter the verification code, review the locations on the consent screen, and select Allow.
slug: dripos-authentication
source_filename: dripos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://support.dripos.com/integrations/dripos-mcp\ndocs: https://support.dripos.com/integrations/dripos-mcp-privacy\nname: Dripos authentication\nnote: Dripos publishes no public REST API or OpenAPI. The only documented programmatic surface is the read-only remote MCP connector at https://mcp.dripos.com/mcp. Its OAuth metadata was read by GET from the published discovery documents (no token, register or login endpoint was called).\nschemes:\n- name: Dripos MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.dripos.com/mcp\n  flows:\n    authorizationCode:\n      issuer: https://auth.dripos.com\n      scopes: [reports:read, offline_access]\n      pkce: S256\n      grant_types: [authorization_code, refresh_token]\n      token_endpoint_auth_methods: [client_secret_post, none]\n      dynamic_client_registration: https://auth.dripos.com/oauth/register\n  bearer_methods: [header]\n  user_sign_in: \"Enter the phone number or email\
  \ on your Dripos account, enter the verification code, review the locations on the consent screen, and select Allow.\"\n  token_lifetimes:\n    access_token: 1 hour, then they expire\n    refresh_grant: until you disconnect, or 7 days idle, or 30 days total, whichever comes first\n    authorization_code: 10 minutes, and codes are single use\n  binding: One company per connection; permissions re-checked on every request (cache up to one minute).\n  evidence:\n  - url: https://mcp.dripos.com/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://auth.dripos.com/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://support.dripos.com/integrations/dripos-mcp-privacy\n    status: 200\n"
source_yaml_url: https://artifacts.apis.io/dripos/authentication/dripos-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Point of Sale
- Coffee Shops
- Restaurants
- Online Ordering
- Kitchen Display System
- Hospitality
- Payments
---
