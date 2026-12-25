---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: mailforagents Authentication
name_suffix: Authentication
oauth_flows: []
overview: mailforagents declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: mailforagents
provider_slug: mailforagents-io
scheme_count: 3
schemes:
- applies_to: MCP server (https://api.mailforagents.io/mcp)
  description: OAuth 2.1 with PKCE (S256) and dynamic client registration. The user signs in and picks which single inbox the client may use. Recommended for Claude and ChatGPT.
  evidence:
  - status: 200
    url: https://api.mailforagents.io/.well-known/oauth-authorization-server
  - status: 200
    url: https://api.mailforagents.io/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://api.mailforagents.io/oauth/authorize
      refresh: true
      registrationUrl: https://api.mailforagents.io/oauth/register
      scopes:
      - read
      - read_send
      - full
      tokenUrl: https://api.mailforagents.io/oauth/token
  name: oauth2
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: MCP server per-inbox URL (https://api.mailforagents.io/mcp/<inbox-short-id>)
  description: 'Per-inbox token generated in the inbox''s MCP connection tab, with a chosen scope (read only or read & send) and an expiry. "It starts with mfa_mcp_ and is shown once." Sent as "Authorization: Bearer mfa_mcp_YOUR_TOKEN". Revocable at any time.'
  name: mcpToken
  prefix: mfa_mcp_
  scheme: bearer
  type: http
- applies_to: REST API
  description: The homepage and llms.txt state "REST API with organization API keys, for backends and CI". The header name and key format are not published.
  evidence:
  - status: 200
    url: https://mailforagents.io/llms.txt
  name: organizationApiKey
  type: apiKey
slug: mailforagents-io-authentication
source_filename: mailforagents-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: mailforagents authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://mailforagents.io/blog/connect-inbox-to-chatgpt-or-claude/\ndocs: https://mailforagents.io/blog/connect-inbox-to-chatgpt-or-claude/\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: MCP server (https://api.mailforagents.io/mcp)\n  description: OAuth 2.1 with PKCE (S256) and dynamic client registration. The user signs in and picks which single inbox the client may use. Recommended for Claude and ChatGPT.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.mailforagents.io/oauth/authorize\n      tokenUrl: https://api.mailforagents.io/oauth/token\n      registrationUrl: https://api.mailforagents.io/oauth/register\n      refresh: true\n      scopes: [read, read_send, full]\n  token_endpoint_auth_methods: [none]\n  evidence:\n  - url: https://api.mailforagents.io/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://api.mailforagents.io/.well-known/oauth-protected-resource\n\
  \    status: 200\n- name: mcpToken\n  type: http\n  scheme: bearer\n  applies_to: MCP server per-inbox URL (https://api.mailforagents.io/mcp/<inbox-short-id>)\n  description: \"Per-inbox token generated in the inbox's MCP connection tab, with a chosen scope (read only or read & send) and an expiry. \\\"It starts with mfa_mcp_ and is shown once.\\\" Sent as \\\"Authorization: Bearer mfa_mcp_YOUR_TOKEN\\\". Revocable at any time.\"\n  prefix: mfa_mcp_\n- name: organizationApiKey\n  type: apiKey\n  applies_to: REST API\n  description: The homepage and llms.txt state \"REST API with organization API keys, for backends and CI\". The header name and key format are not published.\n  evidence:\n  - url: https://mailforagents.io/llms.txt\n    status: 200\n"
source_yaml_url: https://artifacts.apis.io/mailforagents-io/authentication/mailforagents-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Email
- AI Agents
- MCP
- Inbox
- Webhooks
- Bulk Email
---
