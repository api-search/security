---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PostSpan Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostSpan declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PostSpan
provider_slug: postspan-io
scheme_count: 2
schemes:
- authorization_endpoint: https://mcp.postspan.io/api/mcp/oauth/authorize
  evidence: well-known/postspan-io-mcp-oauth-authorization-server.json
  flows:
  - authorization_code
  issuer: https://mcp.postspan.io/api/mcp/oauth
  name: oauth2
  pkce: S256
  quote: Sign-in uses OAuth 2.1 with PKCE. No API key is pasted into Claude.
  registration_endpoint: https://mcp.postspan.io/api/mcp/oauth/register
  scopes:
  - mcp:read
  - mcp:write
  token_endpoint: https://mcp.postspan.io/api/mcp/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- env_var: POSTSPAN_API_KEY
  evidence: https://postspan.io/agents/manus
  in: header
  name: apiKey
  quote: 'API key: Bearer YOUR_POSTSPAN_API_KEY Create the API key in PostSpan under Settings → API.'
  scheme: bearer
  type: http
slug: postspan-io-authentication
source_filename: postspan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://postspan.io/docs/claude\ndocs: https://postspan.io/docs/claude\nsummary: PostSpan publishes no REST API reference. Its agent surfaces (hosted MCP server, CLI, agent skill) authenticate\n  either with OAuth 2.1 + PKCE against the MCP authorization server or with a PostSpan API key passed as a Bearer\n  token / POSTSPAN_API_KEY environment variable.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  issuer: https://mcp.postspan.io/api/mcp/oauth\n  authorization_endpoint: https://mcp.postspan.io/api/mcp/oauth/authorize\n  token_endpoint: https://mcp.postspan.io/api/mcp/oauth/token\n  registration_endpoint: https://mcp.postspan.io/api/mcp/oauth/register\n  scopes:\n  - mcp:read\n  - mcp:write\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  evidence: well-known/postspan-io-mcp-oauth-authorization-server.json\n  quote: Sign-in uses OAuth\
  \ 2.1 with PKCE. No API key is pasted into Claude.\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  env_var: POSTSPAN_API_KEY\n  quote: 'API key: Bearer YOUR_POSTSPAN_API_KEY Create the API key in PostSpan under Settings → API.'\n  evidence: https://postspan.io/agents/manus\ndocs_also:\n- https://postspan.io/agents/manus\n- https://postspan.io/agents/codex\n"
source_yaml_url: https://artifacts.apis.io/postspan-io/authentication/postspan-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- Content Publishing
- MCP
- AI Agents
- Marketing
---
