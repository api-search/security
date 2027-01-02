---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Umba Authentication
name_suffix: Authentication
oauth_flows: []
overview: Umba declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Umba
provider_slug: umba
scheme_count: 2
schemes:
- applies_to: Umba Actions MCP server (https://api.umba.com/mcp/actions)
  bearer_methods:
  - header
  evidence: https://api.umba.com/.well-known/oauth-protected-resource/mcp/actions
  flows:
    authorizationCode:
      authorizationUrl: https://api.umba.com/oauth/authorize
      pkce: S256
      refresh_token: true
      registrationUrl: https://api.umba.com/oauth/register
      revocationUrl: https://api.umba.com/oauth/revoke
      scopes:
      - actions:read
      - actions:write
      tokenUrl: https://api.umba.com/oauth/token
      token_endpoint_auth_methods:
      - none
  name: Umba Actions OAuth
  type: oauth2
- applies_to: Umba Partner API and Trade Finance API
  description: Partners create and rotate sandbox API keys in the partner dashboard after Umba approval; the Trade Finance API example sends "Authorization Bearer <access token>" with a "Signature <request signature>" header, and the Partner API page states signed calls for money movement.
  evidence: https://umba.com/kenya/trade-finance-api
  name: Partner API keys + signed requests
  scheme: bearer
  type: http
slug: umba-authentication
source_filename: umba-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.umba.com/.well-known/oauth-authorization-server\ndocs: https://umba.com/kenya/partner-api\nschemes:\n- name: Umba Actions OAuth\n  type: oauth2\n  applies_to: Umba Actions MCP server (https://api.umba.com/mcp/actions)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.umba.com/oauth/authorize\n      tokenUrl: https://api.umba.com/oauth/token\n      revocationUrl: https://api.umba.com/oauth/revoke\n      registrationUrl: https://api.umba.com/oauth/register\n      pkce: S256\n      refresh_token: true\n      token_endpoint_auth_methods: [none]\n      scopes: [actions:read, actions:write]\n  bearer_methods: [header]\n  evidence: https://api.umba.com/.well-known/oauth-protected-resource/mcp/actions\n- name: Partner API keys + signed requests\n  type: http\n  scheme: bearer\n  applies_to: Umba Partner API and Trade Finance API\n  description: Partners create and rotate sandbox API keys in the partner\
  \ dashboard after Umba approval; the Trade Finance API example sends \"Authorization Bearer <access token>\" with a \"Signature <request signature>\" header, and the Partner API page states signed calls for money movement.\n  evidence: https://umba.com/kenya/trade-finance-api\nnote: The Partner and Trade Finance API reference is gated behind Umba approval (partner dashboard), so token issuance details for those APIs are not public. OAuth metadata was read from the provider's own well-known documents; no token, registration or authorization endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/umba/authentication/umba-authentication.yml
summary_line: 2 schemes
tags:
- Savings
- Loans
- Payments
- Business Banking
- Consumer Banking
- Trade Finance
---
