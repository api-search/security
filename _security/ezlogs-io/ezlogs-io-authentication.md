---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: EZLogs Authentication
name_suffix: Authentication
oauth_flows: []
overview: EZLogs declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: EZLogs
provider_slug: ezlogs-io
scheme_count: 3
schemes:
- applies_to: MCP server
  authorization_url: https://app.ezlogs.io/oauth/authorize
  flows:
  - authorization_code
  name: oauth2
  note: Each connection belongs to one user and one EZLogs company. Access tokens are short-lived, and you can revoke a connected app any time from Settings → Connectors → MCP.
  pkce: S256
  registration_url: https://app.ezlogs.io/register
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://app.ezlogs.io/oauth/token
  type: oauth2
- applies_to: MCP server (scheduled / non-interactive)
  env_var: EZLOGS_MCP_TOKEN
  header: Authorization
  name: api-key-bearer
  note: An admin opens Settings → Install & keys and creates an API key (reads). It can read your whole activity log.
  scheme: bearer
  type: http
- applies_to: Event ingestion by the open-source agents (not a documented public API)
  docs: https://ezlogs.io/
  env_var: EZLOGS_PROJECT_TOKEN
  name: project-token
  type: apiKey
slug: ezlogs-io-authentication
source_filename: ezlogs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ezlogs.io/mcp/\n- https://app.ezlogs.io/.well-known/oauth-authorization-server\n- https://app.ezlogs.io/.well-known/oauth-protected-resource\ndocs: https://ezlogs.io/mcp/\nsummary: The only public API surface is the remote MCP server at https://app.ezlogs.io/mcp. Interactive clients\n  sign in with OAuth 2.1 (authorization code + PKCE S256, dynamic client registration); unattended runs use an admin-created\n  read API key sent as a Bearer token. Agents installed in the customer app authenticate with a project token (EZLOGS_PROJECT_TOKEN,\n  ezlsrv_ prefix shown as a placeholder in the install docs).\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  authorization_url: https://app.ezlogs.io/oauth/authorize\n  token_url: https://app.ezlogs.io/oauth/token\n  registration_url: https://app.ezlogs.io/register\n  pkce: S256\n  scopes:\n  - mcp\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n\
  \  - client_secret_basic\n  applies_to: MCP server\n  note: Each connection belongs to one user and one EZLogs company. Access tokens are short-lived, and you can revoke\n    a connected app any time from Settings → Connectors → MCP.\n- name: api-key-bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  env_var: EZLOGS_MCP_TOKEN\n  applies_to: MCP server (scheduled / non-interactive)\n  note: An admin opens Settings → Install & keys and creates an API key (reads). It can read your whole activity\n    log.\n- name: project-token\n  type: apiKey\n  env_var: EZLOGS_PROJECT_TOKEN\n  applies_to: Event ingestion by the open-source agents (not a documented public API)\n  docs: https://ezlogs.io/\n"
source_yaml_url: https://artifacts.apis.io/ezlogs-io/authentication/ezlogs-io-authentication.yml
summary_line: 3 schemes
tags:
- Activity Logs
- Audit Logs
- Observability
- Ruby on Rails
- Next.js
- Supabase
- MCP
- AI Agents
- Developer Tools
---
