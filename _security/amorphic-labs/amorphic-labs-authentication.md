---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Amorphic Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Amorphic Labs declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Amorphic Labs
provider_slug: amorphic-labs
scheme_count: 4
schemes:
- applies_to:
  - AgentMuxer API (POST /v1/run)
  - remote MCP server
  description: 'Applications send their application key as a bearer token: Authorization: Bearer <application key>. The SDK reads AGENTMUXER_API_KEY unless apiKey is passed. Keys must stay on the server, and the SDK refuses to use a key in a browser.'
  name: applicationKey
  scheme: bearer
  type: http
- applies_to:
  - Admin API
  description: Admin keys are created on the dashboard's Applications page and manage applications, keys, caps and usage through https://api.agentmuxer.com/v1/admin. Admin keys manage applications, and application keys make calls.
  docs: https://github.com/amorphic-labs/docs/blob/main/changelog.mdx
  name: adminKey
  scheme: bearer
  type: http
- applies_to:
  - remote MCP server
  description: Personal clients sign in with OAuth when they connect to https://mcp.agentmuxer.com/mcp. The first request answers with a standard HTTP 401 challenge, and clients that support MCP authorization open browser sign-in. API keys do not need OAuth. No scope list is published.
  name: mcpOAuth
  type: oauth2
- description: Since SDK 0.3.0, accessToken is accepted instead of apiKey for an already-issued AgentMuxer access token.
  docs: https://github.com/amorphic-labs/docs/blob/main/changelog.mdx
  name: accessToken
  scheme: bearer
  type: http
slug: amorphic-labs-authentication
source_filename: amorphic-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://github.com/amorphic-labs/docs/blob/main/reference/mcp.mdx\ndocs: https://github.com/amorphic-labs/docs/blob/main/reference/mcp.mdx\nnote: No OpenAPI is published, so this comes only from the docs source. The service is retired, and its hosts did not resolve on 2026-12-09.\nschemes:\n- name: applicationKey\n  type: http\n  scheme: bearer\n  description: 'Applications send their application key as a bearer token: Authorization: Bearer <application key>. The SDK reads AGENTMUXER_API_KEY unless apiKey is passed. Keys must stay on the server, and the SDK refuses to use a key in a browser.'\n  applies_to: [AgentMuxer API (POST /v1/run), remote MCP server]\n- name: adminKey\n  type: http\n  scheme: bearer\n  description: Admin keys are created on the dashboard's Applications page and manage applications, keys, caps and usage through https://api.agentmuxer.com/v1/admin. Admin keys manage applications, and application keys make\
  \ calls.\n  applies_to: [Admin API]\n  docs: https://github.com/amorphic-labs/docs/blob/main/changelog.mdx\n- name: mcpOAuth\n  type: oauth2\n  description: Personal clients sign in with OAuth when they connect to https://mcp.agentmuxer.com/mcp. The first request answers with a standard HTTP 401 challenge, and clients that support MCP authorization open browser sign-in. API keys do not need OAuth. No scope list is published.\n  applies_to: [remote MCP server]\n- name: accessToken\n  type: http\n  scheme: bearer\n  description: Since SDK 0.3.0, accessToken is accepted instead of apiKey for an already-issued AgentMuxer access token.\n  docs: https://github.com/amorphic-labs/docs/blob/main/changelog.mdx\n"
source_yaml_url: https://artifacts.apis.io/amorphic-labs/authentication/amorphic-labs-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Agent Tools
- MCP
- Marketplace
- API Routing
- Y Combinator
---
