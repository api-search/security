---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: newsites.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: newsites.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: newsites.io
provider_slug: newsites-io
scheme_count: 2
schemes:
- applies_to: https://api.newsites.io/mcp
  authorization_url: https://newsites.io/oauth/authorize
  dynamic_client_registration: true
  evidence: https://newsites.io/.well-known/oauth-authorization-server (200), https://api.newsites.io/.well-known/oauth-protected-resource/mcp (200)
  flow: authorizationCode
  name: oauth2
  note: Used by Claude, ChatGPT, Grok Build and Gemini CLI ("sign in, no key needed").
  pkce: S256
  registration_endpoint: https://newsites.io/oauth/register
  scopes:
  - mcp:use
  token_url: https://newsites.io/oauth/token
  type: oauth2
- applies_to: https://api.newsites.io/mcp
  format: 'Authorization: Bearer YOUR_KEY'
  header: Authorization
  issued_at: account settings, "MCP & API key"
  name: bearerApiKey
  note: Used by Claude Code and Cursor. Key replacement, revocation or a password change forces re-authentication.
  revocation: Revoke under MCP & API key in account settings; "It stops working at once."
  scheme: bearer
  type: http
slug: newsites-io-authentication
source_filename: newsites-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: newsites.io authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://newsites.io/mcp-server\ndocs: https://newsites.io/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://newsites.io/oauth/authorize\n  token_url: https://newsites.io/oauth/token\n  registration_endpoint: https://newsites.io/oauth/register\n  dynamic_client_registration: true\n  scopes: [mcp:use]\n  applies_to: https://api.newsites.io/mcp\n  evidence: https://newsites.io/.well-known/oauth-authorization-server (200), https://api.newsites.io/.well-known/oauth-protected-resource/mcp (200)\n  note: Used by Claude, ChatGPT, Grok Build and Gemini CLI (\"sign in, no key needed\").\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_KEY'\n  applies_to: https://api.newsites.io/mcp\n  issued_at: account settings, \"MCP & API key\"\n  revocation: Revoke under MCP\
  \ & API key in account settings; \"It stops working at once.\"\n  note: Used by Claude Code and Cursor. Key replacement, revocation or a password change forces re-authentication.\nrequirements: A newsites.io account with a verified email address; a free account works.\n"
source_yaml_url: https://artifacts.apis.io/newsites-io/authentication/newsites-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Websites
- Domains
- Lead Generation
- Market Research
- MCP
- Web Analytics
---
