---
anonymous_access: false
api_key_in: []
api_specs:
- filename: grddd-io-executions-api-openapi.yml
  format: yaml
  label: GRDDD Executions API
  slug: grddd-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grddd-io/openapi/grddd-io-executions-api-openapi.yml
- filename: grddd-io-systems-api-openapi.yml
  format: yaml
  label: GRDDD Systems API
  slug: grddd-io-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grddd-io/openapi/grddd-io-systems-api-openapi.yml
- filename: grddd-io-workflows-api-openapi.yml
  format: yaml
  label: GRDDD Workflows API
  slug: grddd-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grddd-io/openapi/grddd-io-workflows-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: GRDDD Authentication
name_suffix: Authentication
oauth_flows: []
overview: GRDDD secures its APIs with http and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GRDDD
provider_slug: grddd-io
scheme_count: 4
schemes:
- bearerFormat: grd_…
  description: An API key from Settings › API keys, bound to one Environment.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/grddd-io-openapi.yml
  type: http
- bearerFormat: gra_…
  description: Registered agent key for the agent gate (POST /api/agent-gate/check, POST /api/traces). An owner or admin registers the agent in Settings › Agents; the key is shown once and only its hash is kept. Bound to one Environment.
  name: agentKey
  scheme: bearer
  sources:
  - https://www.grddd.io/connect/agents
  type: http
- client_id_metadata_document_supported: true
  description: OAuth for the remote MCP server at https://www.grddd.io/api/mcp; the user signs in and picks the one Environment the connection may reach.
  flows:
    authorizationCode:
      authorizationUrl: https://www.grddd.io/api/oauth/authorize
      refreshUrl: https://www.grddd.io/api/oauth/token
      scopes:
        mcp: MCP access to one Environment
        offline_access: refresh tokens
      tokenUrl: https://www.grddd.io/api/oauth/token
  name: mcpOAuth
  pkce: S256
  revocation_endpoint: https://www.grddd.io/api/oauth/revoke
  sources:
  - https://www.grddd.io/.well-known/oauth-authorization-server
  - https://www.grddd.io/.well-known/oauth-protected-resource
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: 'For MCP clients that cannot sign in: a token created in Settings · Claude, shown once, sent as Authorization: Bearer <token>.'
  name: mcpToken
  scheme: bearer
  sources:
  - https://www.grddd.io/connect/claude
  type: http
slug: grddd-io-authentication
source_filename: grddd-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/grddd-io-openapi.yml\n- https://www.grddd.io/connect/agents\n- https://www.grddd.io/connect/claude\n- https://www.grddd.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: grd_…\n  description: An API key from Settings › API keys, bound to one Environment.\n  sources:\n  - openapi/grddd-io-openapi.yml\n- name: agentKey\n  type: http\n  scheme: bearer\n  bearerFormat: gra_…\n  description: Registered agent key for the agent gate (POST /api/agent-gate/check, POST /api/traces). An owner or admin registers the agent in Settings › Agents; the key is shown once and only its hash is kept. Bound to one Environment.\n  sources:\n  - https://www.grddd.io/connect/agents\n- name: mcpOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.grddd.io/api/oauth/authorize\n      tokenUrl:\
  \ https://www.grddd.io/api/oauth/token\n      refreshUrl: https://www.grddd.io/api/oauth/token\n      scopes:\n        mcp: MCP access to one Environment\n        offline_access: refresh tokens\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://www.grddd.io/api/oauth/revoke\n  description: OAuth for the remote MCP server at https://www.grddd.io/api/mcp; the user signs in and picks the one Environment the connection may reach.\n  sources:\n  - https://www.grddd.io/.well-known/oauth-authorization-server\n  - https://www.grddd.io/.well-known/oauth-protected-resource\n- name: mcpToken\n  type: http\n  scheme: bearer\n  description: 'For MCP clients that cannot sign in: a token created in Settings · Claude, shown once, sent as Authorization: Bearer <token>.'\n  sources:\n  - https://www.grddd.io/connect/claude\ndocs: https://www.grddd.io/connect/claude\n"
source_yaml_url: https://artifacts.apis.io/grddd-io/authentication/grddd-io-authentication.yml
summary_line: http/oauth2 · 4 schemes
tags:
- AI Agents
- Agent Governance
- Approvals
- Audit Trail
- MCP
- Workflows
- Automation
- Company
---
