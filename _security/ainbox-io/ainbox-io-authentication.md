---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: aInbox Authentication
name_suffix: Authentication
oauth_flows: []
overview: aInbox declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: aInbox
provider_slug: ainbox-io
scheme_count: 1
schemes:
- applies_to: https://mcp.ainbox.io/
  bearer_methods:
  - header
  evidence:
  - status: 200
    url: https://mcp.ainbox.io/.well-known/oauth-authorization-server
  - status: 200
    url: https://mcp.ainbox.io/.well-known/oauth-protected-resource
  - note: 'anonymous initialize answered WWW-Authenticate: Bearer resource_metadata=...'
    status: 401
    url: https://mcp.ainbox.io/
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.ainbox.io/oauth/authorize
      refreshUrl: https://mcp.ainbox.io/oauth/token
      scopes:
        messages:read: Read messages
        messages:write: Send and reply to messages
      tokenUrl: https://mcp.ainbox.io/oauth/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://mcp.ainbox.io/oauth/register
  resource_indicators_supported: true
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
slug: ainbox-io-authentication
source_filename: ainbox-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://ainbox.io/connect\ndocs: https://ainbox.io/llms-full.txt\nsummary: The aInbox MCP server is protected by OAuth 2.1 (authorization code with PKCE S256, refresh tokens) with dynamic client registration; end users sign in with Google, an emailed one-time code or WeChat.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.ainbox.io/\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.ainbox.io/oauth/authorize\n      tokenUrl: https://mcp.ainbox.io/oauth/token\n      refreshUrl: https://mcp.ainbox.io/oauth/token\n      scopes:\n        messages:read: Read messages\n        messages:write: Send and reply to messages\n  pkce: S256\n  registration_endpoint: https://mcp.ainbox.io/oauth/register\n  token_endpoint_auth_methods: [none, client_secret_basic, client_secret_post]\n  bearer_methods: [header]\n  resource_indicators_supported: true\n  evidence:\n  - url: https://mcp.ainbox.io/.well-known/oauth-authorization-server\n\
  \    status: 200\n  - url: https://mcp.ainbox.io/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://mcp.ainbox.io/\n    status: 401\n    note: 'anonymous initialize answered WWW-Authenticate: Bearer resource_metadata=...'\nuser_sign_in:\n  methods: [Google, email one-time code, WeChat]\n  source: https://ainbox.io/llms-full.txt\n  note: Sign-in codes come from verify@ainbox.io, expire after 10 minutes, at most 5 per hour (https://ainbox.io/support).\n"
source_yaml_url: https://artifacts.apis.io/ainbox-io/authentication/ainbox-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- AI Agents
- MCP
- Messaging
- Inbox
- OAuth
---
