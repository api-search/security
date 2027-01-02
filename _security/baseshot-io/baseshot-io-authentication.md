---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: BaseShot Authentication
name_suffix: Authentication
oauth_flows: []
overview: BaseShot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BaseShot
provider_slug: baseshot-io
scheme_count: 1
schemes:
- applies_to: https://baseshot.io/mcp
  authorization_endpoint: https://clerk.baseshot.io/oauth/authorize
  bearer_methods:
  - header
  device_authorization_endpoint: https://clerk.baseshot.io/oauth/device_authorization
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://clerk.baseshot.io
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://clerk.baseshot.io/oauth/register
  resource_scopes:
  - profile
  - email
  revocation_endpoint: https://clerk.baseshot.io/oauth/token/revoke
  token_endpoint: https://clerk.baseshot.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
  unauthenticated_response: 401 Bearer error="invalid_token", error_description="Sign in to BaseShot to continue."
slug: baseshot-io-authentication
source_filename: baseshot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://baseshot.io/.well-known/oauth-protected-resource\n- https://baseshot.io/.well-known/oauth-authorization-server\n- https://baseshot.io/mcp\ndocs: https://baseshot.io/agents/connector\nsummary: >-\n  The hosted BaseShot MCP server (https://baseshot.io/mcp) is an OAuth 2.0 protected resource.\n  Its protected-resource metadata names Clerk (https://clerk.baseshot.io) as the authorization\n  server; clients send a bearer token in the Authorization header. The authorization server\n  advertises authorization code with PKCE (S256), refresh tokens, the device authorization grant\n  and dynamic client registration. The privacy policy states \"Authentication is provided by Clerk.\"\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://baseshot.io/mcp\n  bearer_methods: [header]\n  issuer: https://clerk.baseshot.io\n  authorization_endpoint: https://clerk.baseshot.io/oauth/authorize\n  token_endpoint: https://clerk.baseshot.io/oauth/token\n\
  \  revocation_endpoint: https://clerk.baseshot.io/oauth/token/revoke\n  device_authorization_endpoint: https://clerk.baseshot.io/oauth/device_authorization\n  registration_endpoint: https://clerk.baseshot.io/oauth/register\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_basic, none, client_secret_post]\n  resource_scopes: [profile, email]\n  unauthenticated_response: '401 Bearer error=\"invalid_token\", error_description=\"Sign in to BaseShot to continue.\"'\n"
source_yaml_url: https://artifacts.apis.io/baseshot-io/authentication/baseshot-io-authentication.yml
summary_line: 1 scheme
tags:
- Screenshots
- Screen Recording
- Video Sharing
- Collaboration
- MCP
- AI Agents
- Productivity
---
