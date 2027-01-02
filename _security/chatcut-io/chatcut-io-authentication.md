---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ChatCut Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChatCut declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ChatCut
provider_slug: chatcut-io
scheme_count: 2
schemes:
- access_token_lifetime: one hour
  applies_to: https://api.chatcut.io/api/external-mcp/mcp
  authorization_url: https://api.chatcut.io/auth/mcp/authorize
  dynamic_client_registration: true
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration_url: https://api.chatcut.io/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://api.chatcut.io/auth/mcp/token
  type: oauth2
- name: bearer
  note: '401 response states "Authorization: Bearer <chatcut API key or JWT> is required"; the docs say there is no API key to copy for connector users.'
  scheme: bearer
  type: http
slug: chatcut-io-authentication
source_filename: chatcut-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://chatcut.io/web-plugin/trae.md\n- https://chatcut.io/docs/muse-connector.md\n- https://api.chatcut.io/.well-known/oauth-authorization-server\n- https://api.chatcut.io/.well-known/oauth-protected-resource\ndocs: https://chatcut.io/web-plugin/trae.md\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://api.chatcut.io/auth/mcp/authorize\n  token_url: https://api.chatcut.io/auth/mcp/token\n  registration_url: https://api.chatcut.io/auth/mcp/register\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  access_token_lifetime: one hour\n  applies_to: https://api.chatcut.io/api/external-mcp/mcp\n- name: bearer\n  type: http\n  scheme: bearer\n  note: '401 response states \"Authorization: Bearer <chatcut API key or JWT> is\
  \ required\"; the docs say there is no API key to copy for connector users.'\n"
source_yaml_url: https://artifacts.apis.io/chatcut-io/authentication/chatcut-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Video Editing
- Video Generation
- MCP
- Agents
- Media
- Captions
---
