---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ruam AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ruam AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ruam AI
provider_slug: ruam-ai
scheme_count: 2
schemes:
- authorization_endpoint: https://mcp.ruam.ai/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code
  - refresh_token
  name: Ruam account OAuth
  pkce: S256
  registration_endpoint: https://mcp.ruam.ai/register
  revocation_endpoint: https://mcp.ruam.ai/revoke
  scopes:
  - ruam:read
  - ruam:write
  - agent:runs
  - memory:read
  - memory:propose
  session_lifetime: 'The connection ended: someone disconnected it, or 90 days passed. (ruam.ai/mcp)'
  token_endpoint: https://mcp.ruam.ai/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- in: unknown
  name: Ruam key for other MCP tools
  note: 'llms.txt: "OpenClaw, Hermes Agent and any other MCP tool: make a key in Ruam and paste it in the tool". Placement not documented.'
  type: apiKey
slug: ruam-ai-authentication
source_filename: ruam-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://ruam.ai/mcp.md\n- https://mcp.ruam.ai/.well-known/oauth-authorization-server\n- https://ruam.ai/llms.txt\ndocs: https://ruam.ai/mcp\nsummary: 'Ruam has no public REST API yet (help center: \"when Ruam''s API opens\"). Its MCP servers use OAuth 2.0 sign-in with the Ruam account; an in-app key is offered for MCP tools without OAuth support, and Cursor run reporting uses a per-computer hooks key.'\nschemes:\n- type: oauth2\n  name: Ruam account OAuth\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://mcp.ruam.ai/authorize\n  token_endpoint: https://mcp.ruam.ai/token\n  registration_endpoint: https://mcp.ruam.ai/register\n  revocation_endpoint: https://mcp.ruam.ai/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  scopes:\n  - ruam:read\n  - ruam:write\n  - agent:runs\n  - memory:read\n\
  \  - memory:propose\n  session_lifetime: 'The connection ended: someone disconnected it, or 90 days passed. (ruam.ai/mcp)'\n- type: apiKey\n  name: Ruam key for other MCP tools\n  in: unknown\n  note: 'llms.txt: \"OpenClaw, Hermes Agent and any other MCP tool: make a key in Ruam and paste it in the tool\". Placement not documented.'\n"
source_yaml_url: https://artifacts.apis.io/ruam-ai/authentication/ruam-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Time Tracking
- Timesheets
- AI Agents
- MCP
- Invoicing
- Workforce Management
- Productivity
---
