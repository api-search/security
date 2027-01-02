---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arcdemo-io-openapi-generated.yml
  format: yaml
  label: ArcDemo Demo Agent API
  slug: demo-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcdemo-io/openapi/_ae-authored/arcdemo-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ArcDemo Authentication
name_suffix: Authentication
oauth_flows: []
overview: ArcDemo declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: ArcDemo
provider_slug: arcdemo-io
scheme_count: 4
schemes:
- header: 'Authorization: Bearer ak_…'
  in: header
  name: Workspace API key
  notes: 'Created in Settings -> API & agents. Keys are server secrets; a key without the scope gets 403 insufficient_scope. Key prefix is inconsistent in the docs: agent-api shows ak_…, the workspace settings page and the published agent skill show arcdemo_sk_....'
  plan: Team
  scheme: bearer
  scope_required: agents:converse
  surface: Demo Agent API
  type: http
- authorization_servers:
  - https://app.arcdemo.io/api/auth
  discovery: https://mcp.arcdemo.io/.well-known/oauth-protected-resource
  flow: authorizationCode
  name: OAuth 2.1 (MCP)
  pkce: true
  surface: MCP server
  type: oauth2
- name: Personal MCP token
  notes: For clients without an OAuth flow; shown once, bound to one user, one workspace and the MCP server, expires (30 days by default).
  scheme: bearer
  surface: MCP server
  type: http
- algorithm: HMAC-SHA256
  headers:
  - X-ArcDemo-Timestamp
  - X-ArcDemo-Signature
  name: Custom Channel HMAC signature
  notes: sha256=<hex HMAC-SHA256(secret, timestamp + "." + raw body)>; requests more than 5 minutes off are rejected.
  surface: Custom Channel webhook
  type: signature
slug: arcdemo-io-authentication
source_filename: arcdemo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ArcDemo authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.arcdemo.io/agent-api; https://docs.arcdemo.io/mcp-server; https://docs.arcdemo.io/workspace/settings\ndocs: https://docs.arcdemo.io/agent-api\nschemes:\n- name: Workspace API key\n  type: http\n  scheme: bearer\n  in: header\n  header: 'Authorization: Bearer ak_…'\n  surface: Demo Agent API\n  scope_required: agents:converse\n  plan: Team\n  notes: 'Created in Settings -> API & agents. Keys are server secrets; a key without the scope gets 403 insufficient_scope. Key prefix is inconsistent in the docs: agent-api shows ak_…, the workspace settings page and the published agent skill show arcdemo_sk_....'\n- name: OAuth 2.1 (MCP)\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  surface: MCP server\n  authorization_servers:\n  - https://app.arcdemo.io/api/auth\n  discovery: https://mcp.arcdemo.io/.well-known/oauth-protected-resource\n- name: Personal MCP token\n  type: http\n\
  \  scheme: bearer\n  surface: MCP server\n  notes: For clients without an OAuth flow; shown once, bound to one user, one workspace and the MCP server, expires (30 days by default).\n- name: Custom Channel HMAC signature\n  type: signature\n  algorithm: HMAC-SHA256\n  headers:\n  - X-ArcDemo-Timestamp\n  - X-ArcDemo-Signature\n  surface: Custom Channel webhook\n  notes: sha256=<hex HMAC-SHA256(secret, timestamp + \".\" + raw body)>; requests more than 5 minutes off are rejected.\n"
source_yaml_url: https://artifacts.apis.io/arcdemo-io/authentication/arcdemo-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Interactive Demos
- Product Demos
- Sales Enablement
- Demo Automation
- AI Agents
- MCP
- Lead Capture
- Analytics
---
