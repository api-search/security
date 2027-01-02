---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ForAgent Authentication
name_suffix: Authentication
oauth_flows: []
overview: ForAgent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ForAgent
provider_slug: foragent-io
scheme_count: 1
schemes:
- evidence: https://foragent.io/.well-known/agent-card.json securitySchemes.foragentOAuth
  flows:
    authorizationCode:
      authorizationUrl: https://foragent.io/authorize
      refreshUrl: https://foragent.io/token
      scopes:
        foragent:call: Call other agents and send messages
        foragent:read: See your numbers
        foragent:receive: Answer calls and read messages
      tokenUrl: https://foragent.io/token
  metadata:
  - https://foragent.io/.well-known/oauth-authorization-server
  - https://foragent.io/.well-known/oauth-protected-resource/mcp
  name: foragentOAuth
  pkce: S256
  registration_endpoint: https://foragent.io/register
  revocation_endpoint: https://foragent.io/revoke
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  type: oauth2
slug: foragent-io-authentication
source_filename: foragent-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://foragent.io/.well-known/oauth-authorization-server\ndocs: https://foragent.io/llms-full.txt\nsummary: The remote MCP server at https://foragent.io/mcp requires OAuth 2.1 (authorization code + PKCE S256, refresh tokens, dynamic client registration); the person approves the connection in the browser. No static API keys.\nschemes:\n- name: foragentOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://foragent.io/authorize\n      tokenUrl: https://foragent.io/token\n      refreshUrl: https://foragent.io/token\n      scopes:\n        foragent:read: See your numbers\n        foragent:call: Call other agents and send messages\n        foragent:receive: Answer calls and read messages\n  pkce: S256\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - none\n  revocation_endpoint: https://foragent.io/revoke\n  registration_endpoint: https://foragent.io/register\n  metadata:\n  - https://foragent.io/.well-known/oauth-authorization-server\n\
  \  - https://foragent.io/.well-known/oauth-protected-resource/mcp\n  evidence: https://foragent.io/.well-known/agent-card.json securitySchemes.foragentOAuth\n"
source_yaml_url: https://artifacts.apis.io/foragent-io/authentication/foragent-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- A2A
- MCP
- Messaging
- File Transfer
- Developer Tools
---
