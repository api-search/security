---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Numbat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Numbat declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Numbat
provider_slug: numbat-io
scheme_count: 2
schemes:
- client_restriction: open only to Claude, Claude Code, ChatGPT and Codex, pinned by client ID
  description: Sign-in uses OAuth 2.1 with PKCE, open only to Claude, Claude Code, ChatGPT and Codex, pinned by client ID.
  flows:
  - authorizationCode
  name: oauth
  pkce: true
  scopes:
  - analytics:read
  - visitors:read
  token_lifetimes:
    access_token: An access token lasts 1 hour.
    refresh_token: Refresh tokens rotate on each use and expire after 90 days unused.
  type: oauth2
- description: For tools that cannot sign in, such as the Claude, OpenAI and xAI APIs, JetBrains IDEs, scripts and your own agents.
  expiry_options:
  - 30 days
  - 60 days
  - 90 days
  header: 'Authorization: Bearer nbt_...'
  key_prefix: nbt_
  name: mcp-api-key
  notes:
  - A key reads data as you and works only on the MCP server.
  - Numbat shows it only once.
  scheme: bearer
  scoped_to: workspace, all websites or only some, and at least one of the read scopes
  type: http
slug: numbat-io-authentication
source_filename: numbat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://numbat.io/docs/integrations/ai-assistants.md\ndocs: https://numbat.io/docs/integrations/ai-assistants\napplies_to: Numbat MCP Server (https://mcp.numbat.io/mcp)\nschemes:\n- name: oauth\n  type: oauth2\n  description: \"Sign-in uses OAuth 2.1 with PKCE, open only to Claude, Claude Code, ChatGPT and Codex, pinned by client ID.\"\n  flows: [authorizationCode]\n  pkce: true\n  client_restriction: \"open only to Claude, Claude Code, ChatGPT and Codex, pinned by client ID\"\n  token_lifetimes:\n    access_token: \"An access token lasts 1 hour.\"\n    refresh_token: \"Refresh tokens rotate on each use and expire after 90 days unused.\"\n  scopes: [analytics:read, visitors:read]\n- name: mcp-api-key\n  type: http\n  scheme: bearer\n  header: \"Authorization: Bearer nbt_...\"\n  key_prefix: nbt_\n  description: \"For tools that cannot sign in, such as the Claude, OpenAI and xAI APIs, JetBrains IDEs, scripts and your own agents.\"\
  \n  expiry_options: [30 days, 60 days, 90 days]\n  scoped_to: workspace, all websites or only some, and at least one of the read scopes\n  notes:\n  - \"A key reads data as you and works only on the MCP server.\"\n  - \"Numbat shows it only once.\"\nsummary:\n  non_interactive: true\n  revocation: \"Choose Disconnect or Revoke to end one. It stops on the next call.\"\n  storage: \"Tokens are stored hashed.\"\n  audit: \"Every call is logged with the tool, time, person and connection or key.\"\nnote: The JavaScript tracker API (numbat(\"track\"|\"identify\"|\"consent\")) runs in the browser on a site's own tracking script and takes no credential.\n"
source_yaml_url: https://artifacts.apis.io/numbat-io/authentication/numbat-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Advertising
- Analytics
- Attribution
- B2B Marketing
- Conversion Tracking
- Model Context Protocol
---
