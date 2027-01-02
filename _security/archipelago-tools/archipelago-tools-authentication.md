---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Archipelago Authentication
name_suffix: Authentication
oauth_flows: []
overview: Archipelago declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Archipelago
provider_slug: archipelago-tools
scheme_count: 3
schemes:
- authorization_url: https://app.archipelago.tools/oauth/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.archipelago.tools
  note: Advertised in RFC 8414 / RFC 9728 metadata; chat apps (claude.ai, ChatGPT) add the MCP URL as a custom connector and are sent to sign in and allow it. The grant reaches the map the browser had chosen.
  pkce: S256
  registration_url: https://app.archipelago.tools/oauth/register
  scopes:
  - map
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://app.archipelago.tools/oauth/token
  type: oauth2
- note: 'Rarely needed: for a tool that neither way reaches, which sends Authorization: Bearer <token>. Make one under Tokens on Account ... works for 30, 90 or 365 days, and is shown once.'
  scheme: bearer
  type: http
- note: '`npx archipelago-sdk connect` opens an approval page showing a code; approve only if it shows the same code. Apps that act as the user show a code typed at /link.'
  type: device-link
slug: archipelago-tools-authentication
source_filename: archipelago-tools-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Archipelago authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.archipelago.tools/.well-known/oauth-authorization-server\n- https://app.archipelago.tools/.well-known/oauth-protected-resource\n- https://app.archipelago.tools/docs/connecting\ndocs: https://app.archipelago.tools/docs/connecting\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://app.archipelago.tools\n  authorization_url: https://app.archipelago.tools/oauth/authorize\n  token_url: https://app.archipelago.tools/oauth/token\n  registration_url: https://app.archipelago.tools/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  scopes: [map]\n  note: Advertised in RFC 8414 / RFC 9728 metadata; chat apps (claude.ai, ChatGPT) add the MCP URL as a custom connector and are sent to sign in and allow it. The grant reaches the map the browser had chosen.\n\
  - type: http\n  scheme: bearer\n  note: \"Rarely needed: for a tool that neither way reaches, which sends Authorization: Bearer <token>. Make one under Tokens on Account ... works for 30, 90 or 365 days, and is shown once.\"\n- type: device-link\n  note: \"`npx archipelago-sdk connect` opens an approval page showing a code; approve only if it shows the same code. Apps that act as the user show a code typed at /link.\"\n"
source_yaml_url: https://artifacts.apis.io/archipelago-tools/authentication/archipelago-tools-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- AI Agents
- Agent Memory
- Knowledge Graph
- Collaboration
- Developer Tools
---
