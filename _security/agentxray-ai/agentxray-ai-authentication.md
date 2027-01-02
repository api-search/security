---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AgentXray Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentXray declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AgentXray
provider_slug: agentxray-ai
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://agentxray.ai/oauth/consent
      refresh: true
      scopes:
      - mcp:read
      - mcp:write
      tokenUrl: https://agentxray.ai/api/mcp/oauth/token
  issuer: https://agentxray.ai
  name: oauth2
  pkce: S256
  registration_endpoint: https://agentxray.ai/api/mcp/oauth/register
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: Token created in AgentXray under Settings -> AI Assistant; read-only or drafting; expires after 90 days; revocable.
  docs: https://agentxray.ai/connect/claude-code
  header: Authorization
  in: header
  name: bearer-token
  scheme: bearer
  type: http
slug: agentxray-ai-authentication
source_filename: agentxray-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://agentxray.ai/.well-known/oauth-authorization-server\n- https://agentxray.ai/.well-known/oauth-protected-resource\n- https://agentxray.ai/docs/mcp\n- https://agentxray.ai/connect/claude-code\ndocs: https://agentxray.ai/docs/mcp\nsummary: The MCP endpoint accepts OAuth 2.0 authorization-code tokens (PKCE S256, dynamic client registration, public\n  clients) for Claude, ChatGPT and Grok, or a seller-created bearer token for Claude Code and other MCP clients.\n  Tokens are read-only or drafting; no connector token can approve a draft.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://agentxray.ai/oauth/consent\n      tokenUrl: https://agentxray.ai/api/mcp/oauth/token\n      refresh: true\n      scopes:\n      - mcp:read\n      - mcp:write\n  pkce: S256\n  registration_endpoint: https://agentxray.ai/api/mcp/oauth/register\n  token_endpoint_auth_methods:\n  - none\n\
  \  issuer: https://agentxray.ai\n- name: bearer-token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: Token created in AgentXray under Settings -> AI Assistant; read-only or drafting; expires after 90\n    days; revocable.\n  docs: https://agentxray.ai/connect/claude-code\n"
source_yaml_url: https://artifacts.apis.io/agentxray-ai/authentication/agentxray-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Amazon
- E-Commerce
- Marketplace Sellers
- Advertising
- MCP
- Analytics
- AI Agents
---
