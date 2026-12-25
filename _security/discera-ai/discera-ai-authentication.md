---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Discera Authentication
name_suffix: Authentication
oauth_flows: []
overview: Discera declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Discera
provider_slug: discera-ai
scheme_count: 1
schemes:
- bearer_methods:
  - header
  description: The AI client redirects the user to Discera's OAuth flow, the user signs in with Clerk (same login as the web app) and authorizes the client for one workspace; the MCP server issues a scoped access token bound to that identity and workspace. Tokens refresh transparently. After revocation a short-lived access token can keep working for up to an hour.
  dynamic_client_registration: https://mcp.discera.ai/register
  evidence:
  - status: 200
    url: https://mcp.discera.ai/.well-known/oauth-protected-resource
  - status: 200
    url: https://mcp.discera.ai/.well-known/oauth-authorization-server
  - note: GET without a token returns {"error":"unauthorized","message":"Missing Bearer token"}
    status: 401
    url: https://mcp.discera.ai/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.discera.ai/oauth/authorize
      refreshUrl: https://mcp.discera.ai/oauth/token
      tokenUrl: https://mcp.discera.ai/oauth/token
  name: oauth2
  pkce: S256
  revocation_endpoint: https://mcp.discera.ai/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: discera-ai-authentication
source_filename: discera-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://discera.ai/help/mcp-server-and-claude\ndocs: https://discera.ai/help/mcp-server-and-claude\napi: discera-ai:discera-mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.discera.ai/oauth/authorize\n      tokenUrl: https://mcp.discera.ai/oauth/token\n      refreshUrl: https://mcp.discera.ai/oauth/token\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  dynamic_client_registration: https://mcp.discera.ai/register\n  revocation_endpoint: https://mcp.discera.ai/oauth/revoke\n  bearer_methods: [header]\n  description: The AI client redirects the user to Discera's OAuth flow, the user signs in with Clerk (same login as the web app) and authorizes the client for one workspace; the MCP server issues a scoped access token bound to that identity and workspace. Tokens refresh transparently. After revocation a short-lived access token can keep working for\
  \ up to an hour.\n  evidence:\n  - url: https://mcp.discera.ai/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://mcp.discera.ai/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://mcp.discera.ai/mcp\n    status: 401\n    note: 'GET without a token returns {\"error\":\"unauthorized\",\"message\":\"Missing Bearer token\"}'\nnote: Endpoints are read from the provider's own OAuth discovery documents (GET only); no auth, token or registration endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/discera-ai/authentication/discera-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Competitive Intelligence
- Artificial Intelligence
- AI Agents
- Sales Enablement
- Battlecards
- Model Context Protocol
- B2B SaaS
---
