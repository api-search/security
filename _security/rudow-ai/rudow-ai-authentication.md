---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rudow-ai-openapi-generated.yml
  format: yaml
  label: Rudow Ingest API
  slug: rudow-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rudow-ai/openapi/_ae-authored/rudow-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Rudow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rudow declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Rudow
provider_slug: rudow-ai
scheme_count: 3
schemes:
- applies_to: Rudow Ingest API (https://api.rudow.ai/v1/ingest)
  docs: https://rudow.ai/docs#direct-api
  header: 'Authorization: Bearer <your-alog_-key>'
  key_prefix: alog_
  name: ingestKey
  obtain: Settings -> Projects -> API keys -> Create key
  scheme: bearer
  type: http
- applies_to: Rudow MCP Server (https://mcp.rudow.ai/mcp)
  docs: https://rudow.ai/docs/mcp
  expiry: Keys don't expire until you revoke them.
  header: 'Authorization: Bearer <key> (llms.txt also names X-Api-Key: <key>)'
  key_prefix: alogmcp_
  name: mcpKey
  obtain: Settings -> Account -> MCP keys; Read & write or Read only
  scheme: bearer
  type: http
- applies_to: Rudow MCP Server
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://app.rudow.ai/oauth/authorize
      refreshUrl: https://api.rudow.ai/oauth/token
      scopes:
        rudow: Access to the Rudow account (all projects or only chosen projects, selected at consent)
      tokenUrl: https://api.rudow.ai/oauth/token
  name: oauth
  pkce: S256
  source: https://api.rudow.ai/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: rudow-ai-authentication
source_filename: rudow-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://rudow.ai/docs\n- https://rudow.ai/docs/mcp\n- https://rudow.ai/llms.txt\n- https://mcp.rudow.ai/.well-known/oauth-protected-resource\n- https://api.rudow.ai/.well-known/oauth-authorization-server\ndocs: https://rudow.ai/docs/mcp\nsummary: 'Two key types that are not interchangeable: project ingest keys (alog_) only send logs; MCP keys (alogmcp_)\n  only read data (or read & write). The MCP server also supports OAuth 2.0 browser sign-in.'\nschemes:\n- name: ingestKey\n  type: http\n  scheme: bearer\n  applies_to: Rudow Ingest API (https://api.rudow.ai/v1/ingest)\n  key_prefix: alog_\n  header: 'Authorization: Bearer <your-alog_-key>'\n  obtain: Settings -> Projects -> API keys -> Create key\n  docs: https://rudow.ai/docs#direct-api\n- name: mcpKey\n  type: http\n  scheme: bearer\n  applies_to: Rudow MCP Server (https://mcp.rudow.ai/mcp)\n  key_prefix: alogmcp_\n  header: 'Authorization: Bearer <key> (llms.txt also\
  \ names X-Api-Key: <key>)'\n  obtain: Settings -> Account -> MCP keys; Read & write or Read only\n  expiry: Keys don't expire until you revoke them.\n  docs: https://rudow.ai/docs/mcp\n- name: oauth\n  type: oauth2\n  applies_to: Rudow MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.rudow.ai/oauth/authorize\n      tokenUrl: https://api.rudow.ai/oauth/token\n      refreshUrl: https://api.rudow.ai/oauth/token\n      scopes:\n        rudow: Access to the Rudow account (all projects or only chosen projects, selected at consent)\n  pkce: S256\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - none\n  source: https://api.rudow.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/rudow-ai/authentication/rudow-ai-authentication.yml
summary_line: 3 schemes
tags:
- Observability
- Logging
- Log Management
- Incident Management
- MCP
- AI Agents
- Monitoring
- Developer Tools
---
