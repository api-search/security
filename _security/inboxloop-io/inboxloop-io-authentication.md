---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: InboxLoop Authentication
name_suffix: Authentication
oauth_flows: []
overview: InboxLoop declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: InboxLoop
provider_slug: inboxloop-io
scheme_count: 1
schemes:
- authorization_url: https://mcp.inboxloop.io/oauth/authorize
  bearer_methods:
  - header
  evidence:
  - status: 200
    url: https://mcp.inboxloop.io/.well-known/oauth-authorization-server
  - status: 200
    url: https://mcp.inboxloop.io/.well-known/oauth-protected-resource
  flows:
  - authorization_code
  - refresh_token
  issuer: https://mcp.inboxloop.io
  name: InboxLoop MCP OAuth
  note: 'Consent page: the user signs in, chooses an organization and clicks Allow; the token is scoped to that organization.'
  pkce: S256
  registration_url: https://mcp.inboxloop.io/oauth/register
  revocation_url: https://mcp.inboxloop.io/oauth/revoke
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - none
  token_url: https://mcp.inboxloop.io/oauth/token
  type: oauth2
slug: inboxloop-io-authentication
source_filename: inboxloop-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://inboxloop.io/docs/ai-connectors\ndocs: https://inboxloop.io/docs/ai-connectors\nsummary: The only programmatic surface is the remote MCP server at https://mcp.inboxloop.io/mcp, which accepts OAuth 2.0 bearer tokens only (authorization code + PKCE S256, dynamic client registration, public clients with no secret). No API keys are issued. The Instagram/Facebook connection itself uses Meta authorization flow, handled server-side.\nschemes:\n- name: InboxLoop MCP OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  issuer: https://mcp.inboxloop.io\n  authorization_url: https://mcp.inboxloop.io/oauth/authorize\n  token_url: https://mcp.inboxloop.io/oauth/token\n  registration_url: https://mcp.inboxloop.io/oauth/register\n  revocation_url: https://mcp.inboxloop.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - mcp\n  evidence:\n \
  \ - url: https://mcp.inboxloop.io/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://mcp.inboxloop.io/.well-known/oauth-protected-resource\n    status: 200\n  note: 'Consent page: the user signs in, chooses an organization and clicks Allow; the token is scoped to that organization.'\n"
source_yaml_url: https://artifacts.apis.io/inboxloop-io/authentication/inboxloop-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Instagram
- Facebook
- Messaging
- Direct Messages
- Marketing Automation
- Social Media
- MCP
- Creators
---
