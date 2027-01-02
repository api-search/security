---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Insomnia Security Suite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Insomnia Security Suite declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Insomnia Security Suite
provider_slug: insom-ai
scheme_count: 4
schemes:
- credentials: https://mcp.insom.ai/portal
  header: 'Authorization: Bearer <API_KEY>'
  key_prefix: insom_live_
  scheme: bearer
  type: http
- in: header
  name: X-API-Key
  type: apiKey
- in: query
  name: api_key
  note: documented as query_param_fallback
  type: apiKey
- authorization_endpoint: https://mcp.insom.ai/oauth/authorize
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:token-exchange
  metadata: https://mcp.insom.ai/.well-known/oauth-authorization-server
  pkce: S256
  token_endpoint: https://mcp.insom.ai/oauth/token
  type: oauth2
slug: insom-ai-authentication
source_filename: insom-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.insom.ai/docs.json\ndocs: https://mcp.insom.ai/docs\nschemes:\n- type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <API_KEY>'\n  key_prefix: insom_live_\n  credentials: https://mcp.insom.ai/portal\n- type: apiKey\n  in: header\n  name: X-API-Key\n- type: apiKey\n  in: query\n  name: api_key\n  note: documented as query_param_fallback\n- type: oauth2\n  authorization_endpoint: https://mcp.insom.ai/oauth/authorize\n  token_endpoint: https://mcp.insom.ai/oauth/token\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce: S256\n  metadata: https://mcp.insom.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/insom-ai/authentication/insom-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Cybersecurity
- Penetration Testing
- Offensive Security
- SAST
- DAST
- MCP
- AI Agents
- Vulnerability Scanning
- DevSecOps
---
