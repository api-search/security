---
anonymous_access: false
api_key_in: []
auth_types: []
description: The hosted MCP server uses OAuth 2.1 with PKCE and dynamic client registration. Clients that cannot do OAuth send a personal token as a bearer token. Operator customers can also create API keys.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Threadify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Threadify declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Threadify
provider_slug: threadify-app
scheme_count: 3
schemes:
- applies_to: https://www.threadify.app/api/mcp/threadify
  authorization_url: https://www.threadify.app/api/mcp/oauth/authorize
  client_authentication: none (public clients)
  evidence: Threadify is a remote MCP server with OAuth sign-in. There is no key to paste.
  flows:
  - authorization_code
  name: OAuth 2.1 (MCP)
  pkce: S256
  registration_url: https://www.threadify.app/api/mcp/oauth/register
  revocation_url: https://www.threadify.app/api/mcp/oauth/revoke
  scopes:
  - all_access
  - read
  - content
  - publish
  - brain
  - replies
  - analytics
  source: https://www.threadify.app/agent-setup.md
  token_lifetime: 'For ChatGPT: an access token that lasts 24 hours and a refresh token that lasts up to 90 days and is replaced each time it is used (privacy policy)'
  token_url: https://www.threadify.app/api/mcp/oauth/token
  type: oauth2
- applies_to: https://www.threadify.app/api/mcp/threadify
  evidence: 'If it can''t do OAuth, the user can make a token on Threadify''s Agent tab, and you send it as `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: Made on Threadify's Agent tab; shown once.
  name: Personal MCP token
  scheme: bearer
  source: https://www.threadify.app/agent-setup.md
  type: http
- applies_to: /api/v1
  evidence: 'Requests authenticate with Authorization: Bearer <key> against /api/v1 .'
  header: Authorization
  how_to_obtain: Settings, then API & Webhooks. The key is shown once.
  name: Operator API key
  plan: Operator
  scheme: bearer
  source: https://www.threadify.app/changelog/operator-api-and-webhooks
  type: http
slug: threadify-app-authentication
source_filename: threadify-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.threadify.app/agent-setup.md\n- https://www.threadify.app/.well-known/oauth-authorization-server\n- https://www.threadify.app/.well-known/oauth-protected-resource\n- https://www.threadify.app/changelog/operator-api-and-webhooks\n- https://www.threadify.app/blog/connect-codex-to-threads-mcp\ndocs: https://www.threadify.app/agent-setup.md\ndescription: The hosted MCP server uses OAuth 2.1 with PKCE and dynamic client registration. Clients that cannot do OAuth send a personal token\n  as a bearer token. Operator customers can also create API keys.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 (MCP)\n  applies_to: https://www.threadify.app/api/mcp/threadify\n  flows:\n  - authorization_code\n  pkce: S256\n  client_authentication: none (public clients)\n  authorization_url: https://www.threadify.app/api/mcp/oauth/authorize\n  token_url: https://www.threadify.app/api/mcp/oauth/token\n  registration_url: https://www.threadify.app/api/mcp/oauth/register\n\
  \  revocation_url: https://www.threadify.app/api/mcp/oauth/revoke\n  scopes:\n  - all_access\n  - read\n  - content\n  - publish\n  - brain\n  - replies\n  - analytics\n  token_lifetime: 'For ChatGPT: an access token that lasts 24 hours and a refresh token that lasts up to 90 days and is replaced each time it\n    is used (privacy policy)'\n  evidence: Threadify is a remote MCP server with OAuth sign-in. There is no key to paste.\n  source: https://www.threadify.app/agent-setup.md\n- type: http\n  scheme: bearer\n  name: Personal MCP token\n  applies_to: https://www.threadify.app/api/mcp/threadify\n  header: Authorization\n  how_to_obtain: Made on Threadify's Agent tab; shown once.\n  evidence: 'If it can''t do OAuth, the user can make a token on Threadify''s Agent tab, and you send it as `Authorization: Bearer <token>`.'\n  source: https://www.threadify.app/agent-setup.md\n- type: http\n  scheme: bearer\n  name: Operator API key\n  applies_to: /api/v1\n  header: Authorization\n  plan:\
  \ Operator\n  how_to_obtain: Settings, then API & Webhooks. The key is shown once.\n  evidence: 'Requests authenticate with Authorization: Bearer <key> against /api/v1 .'\n  source: https://www.threadify.app/changelog/operator-api-and-webhooks\n"
source_yaml_url: https://artifacts.apis.io/threadify-app/authentication/threadify-app-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- Social Media
- Publishing
- Scheduling
- Content Creation
- Threads
- AI Agents
---
