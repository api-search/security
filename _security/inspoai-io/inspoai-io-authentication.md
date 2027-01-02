---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: InspoAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: InspoAI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: InspoAI
provider_slug: inspoai-io
scheme_count: 3
schemes:
- applies_to: https://app.inspoai.io/mcp
  authorization_endpoint: https://app.inspoai.io/oauth/authorize
  dynamic_client_registration: true
  evidence: https://app.inspoai.io/.well-known/oauth-authorization-server
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: Claude, ChatGPT and Claude Code sign in with your InspoAI account.
  pkce: S256
  registration_endpoint: https://app.inspoai.io/mcp/oauth/register
  scopes:
  - mcp
  token_endpoint: https://app.inspoai.io/mcp/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://app.inspoai.io/mcp
  header: 'Authorization: Bearer YOUR_API_KEY'
  key_management: https://app.inspoai.io/mcp
  name: bearer-api-key
  note: Cursor and Codex use an API key, which you create at app.inspoai.io/mcp.
  scheme: bearer
  type: http
- applies_to: https://app.inspoai.io/mcp/motion
  name: none
  note: Inspo Motion is a free MCP with no login (tools/list answered 200 anonymously).
  type: none
slug: inspoai-io-authentication
source_filename: inspoai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.inspoai.io/mcp\ndocs: https://www.inspoai.io/mcp\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  authorization_endpoint: https://app.inspoai.io/oauth/authorize\n  token_endpoint: https://app.inspoai.io/mcp/oauth/token\n  registration_endpoint: https://app.inspoai.io/mcp/oauth/register\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - mcp\n  grant_types:\n  - authorization_code\n  - refresh_token\n  evidence: https://app.inspoai.io/.well-known/oauth-authorization-server\n  applies_to: https://app.inspoai.io/mcp\n  note: Claude, ChatGPT and Claude Code sign in with your InspoAI account.\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer YOUR_API_KEY'\n  key_management: https://app.inspoai.io/mcp\n  applies_to: https://app.inspoai.io/mcp\n  note: Cursor and Codex use an API key, which you create\
  \ at app.inspoai.io/mcp.\n- name: none\n  type: none\n  applies_to: https://app.inspoai.io/mcp/motion\n  note: Inspo Motion is a free MCP with no login (tools/list answered 200 anonymously).\n"
source_yaml_url: https://artifacts.apis.io/inspoai-io/authentication/inspoai-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Design
- UI Design
- Design Inspiration
- MCP
- Artificial Intelligence
- Open Source
- Figma
---
