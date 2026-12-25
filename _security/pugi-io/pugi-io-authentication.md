---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Pugi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pugi declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Pugi
provider_slug: pugi-io
scheme_count: 4
schemes:
- description: 'Agent API key sent as Authorization: Bearer pugi_agent_... ; created with POST /api/agent/v1/keys (shown once), optional per-key scopes (list of tool names) and daily_cap_usd (default 5, up to 500). Revoke with DELETE /api/agent/v1/keys/self.'
  name: agentApiKey
  prefix: pugi_agent_
  scheme: bearer
  type: http
- description: For MCP connectors (Claude, ChatGPT, Claude Code). OAuth 2.1 authorization code with PKCE (S256), dynamic client registration, rotating refresh tokens; access tokens last an hour. Authorization server https://api.pugi.io (metadata at /.well-known/oauth-authorization-server); a tokenless tool call answers 401 with WWW-Authenticate resource_metadata pointing at /.well-known/oauth-protected-resource/api/agent/v1/mcp.
  flows:
  - authorizationCode
  name: oauth
  scopes:
  - agent
  type: oauth2
- description: Pugi Code CLI uses device-flow OAuth (pugi login); for non-interactive use export PUGI_API_KEY, which takes precedence over a stored credential.
  docs: https://docs.pugi.dev/login.md
  in: env
  name: cliApiKey
  type: apiKey
- description: Anvil AI gateway key from app.pugi.io/settings/keys, used as ANVIL_API_KEY or via pugi auth login --provider anvil.
  docs: https://docs.pugi.dev/anvil.md
  name: anvilApiKey
  type: apiKey
slug: pugi-io-authentication
source_filename: pugi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pugi.io/agents.md\ndocs: https://pugi.io/agents.md\nschemes:\n- name: agentApiKey\n  type: http\n  scheme: bearer\n  description: 'Agent API key sent as Authorization: Bearer pugi_agent_... ; created with POST /api/agent/v1/keys (shown once), optional per-key scopes (list of tool names) and daily_cap_usd (default 5, up to 500). Revoke with DELETE /api/agent/v1/keys/self.'\n  prefix: pugi_agent_\n- name: oauth\n  type: oauth2\n  description: 'For MCP connectors (Claude, ChatGPT, Claude Code). OAuth 2.1 authorization code with PKCE (S256), dynamic client registration, rotating refresh tokens; access tokens last an hour. Authorization server https://api.pugi.io (metadata at /.well-known/oauth-authorization-server); a tokenless tool call answers 401 with WWW-Authenticate resource_metadata pointing at /.well-known/oauth-protected-resource/api/agent/v1/mcp.'\n  flows: [authorizationCode]\n  scopes: [agent]\n- name: cliApiKey\n\
  \  type: apiKey\n  in: env\n  description: Pugi Code CLI uses device-flow OAuth (pugi login); for non-interactive use export PUGI_API_KEY, which takes precedence over a stored credential.\n  docs: https://docs.pugi.dev/login.md\n- name: anvilApiKey\n  type: apiKey\n  description: Anvil AI gateway key from app.pugi.io/settings/keys, used as ANVIL_API_KEY or via pugi auth login --provider anvil.\n  docs: https://docs.pugi.dev/anvil.md\n"
source_yaml_url: https://artifacts.apis.io/pugi-io/authentication/pugi-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- App Builder
- Website Builder
- No Code
- MCP
- CLI
- Security Scanning
---
