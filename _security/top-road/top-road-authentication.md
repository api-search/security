---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Top Road Authentication
name_suffix: Authentication
oauth_flows: []
overview: Top Road declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Top Road
provider_slug: top-road
scheme_count: 2
schemes:
- applies_to: https://gpt-tools.co/api/user/mcp/server
  authorization_response_iss_parameter_supported: true
  bearer_challenge: Bearer resource_metadata="https://gpt-tools.co/.well-known/oauth-protected-resource"
  code_challenge_methods_supported:
  - S256
  evidence: well-known/top-road-gpt-tools-oauth-authorization-server.json
  flows:
    authorizationCode:
      authorizationUrl: https://gpt-tools.co/api/user/mcp/server?oauth=authorize
      tokenUrl: https://gpt-tools.co/api/user/mcp/server?oauth=token
  grant_types_supported:
  - authorization_code
  issuer: https://gpt-tools.co
  name: gpt-tools-oauth
  registration_endpoint: https://gpt-tools.co/api/user/mcp/server?oauth=register
  response_types_supported:
  - code
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
- applies_to: https://gpt-tools.co/app
  description: you'll be prompted to sign in using either your email address (with email verification) or your Google account.
  evidence: https://toproad.ai/blog/gettingstarted
  name: dashboard-login
  type: interactive
slug: top-road-authentication
source_filename: top-road-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Top Road authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://gpt-tools.co/.well-known/oauth-authorization-server\n- https://gpt-tools.co/.well-known/oauth-protected-resource\ndocs: https://toproad.ai/blog/gettingstarted\nsummary: The GPT Tools MCP server (https://gpt-tools.co/api/user/mcp/server) is protected by OAuth 2.0 authorization code with PKCE (S256) and public clients (token_endpoint_auth_methods_supported none), with dynamic client registration, as published in gpt-tools.co's RFC 8414 / RFC 9728 metadata. Creator dashboard sign-in is by email verification or Google account per the getting-started guide.\nschemes:\n- name: gpt-tools-oauth\n  type: oauth2\n  applies_to: https://gpt-tools.co/api/user/mcp/server\n  issuer: https://gpt-tools.co\n  flows:\n    authorizationCode:\n      authorizationUrl: https://gpt-tools.co/api/user/mcp/server?oauth=authorize\n      tokenUrl: https://gpt-tools.co/api/user/mcp/server?oauth=token\n  registration_endpoint:\
  \ https://gpt-tools.co/api/user/mcp/server?oauth=register\n  response_types_supported: [code]\n  grant_types_supported: [authorization_code]\n  token_endpoint_auth_methods_supported: [none]\n  code_challenge_methods_supported: [S256]\n  authorization_response_iss_parameter_supported: true\n  bearer_challenge: Bearer resource_metadata=\"https://gpt-tools.co/.well-known/oauth-protected-resource\"\n  evidence: well-known/top-road-gpt-tools-oauth-authorization-server.json\n- name: dashboard-login\n  type: interactive\n  applies_to: https://gpt-tools.co/app\n  description: you'll be prompted to sign in using either your email address (with email verification) or your Google account.\n  evidence: https://toproad.ai/blog/gettingstarted\n"
source_yaml_url: https://artifacts.apis.io/top-road/authentication/top-road-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- GPT Store
- Monetization
- Payments
- Subscription
- Analytics
- No-Code
---
