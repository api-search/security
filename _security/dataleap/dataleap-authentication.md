---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dataleap Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dataleap declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dataleap
provider_slug: dataleap
scheme_count: 2
schemes:
- applies_to:
  - Dataleap Admin API
  - Dataleap Compliance API
  base_url: https://api.dataleap.ai
  expiry_options:
  - Never
  - 30 days
  - 90 days
  - 1 year
  - Custom
  format: 'Authorization: Bearer <DATALEAP_ADMIN_API_KEY>'
  header: Authorization
  in: header
  key_prefix: dl_admin_
  name: organization-api-key
  notes: Never put the key in the URL, a query parameter, or the request body. The prefix routes the request to the organization's region. A missing, malformed, or wrong kind of key is refused with 401 before reaching the region.
  owner: organization
  plan: Enterprise (including Enterprise trial)
  scheme: bearer
  scoped: true
  shown_once: true
  type: http
- applies_to:
  - Dataleap MCP Server
  endpoint: https://api.dataleap.ai/v1/mcp
  expiry_options:
  - 30 days
  - 90 days (default)
  - 1 year
  format: 'Authorization: Bearer dl_mcp_...'
  header: Authorization
  in: header
  key_prefix: dl_mcp_
  name: personal-mcp-key
  owner: member
  plan: every plan (admin scopes Agents, Budgets, Agent controls are Enterprise only)
  scheme: bearer
  scoped: true
  source: https://docs.dataleap.ai/developer/mcp-server
  type: http
  www_authenticate: Bearer realm="dataleap-mcp"
slug: dataleap-authentication
source_filename: dataleap-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.dataleap.ai/developer/authentication\ndocs: https://docs.dataleap.ai/developer/authentication\nname: Dataleap authentication\nschemes:\n- name: organization-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <DATALEAP_ADMIN_API_KEY>'\n  key_prefix: dl_admin_\n  applies_to: [Dataleap Admin API, Dataleap Compliance API]\n  base_url: https://api.dataleap.ai\n  owner: organization\n  scoped: true\n  expiry_options: [Never, 30 days, 90 days, 1 year, Custom]\n  shown_once: true\n  plan: Enterprise (including Enterprise trial)\n  notes: Never put the key in the URL, a query parameter, or the request body. The prefix routes the request to the organization's region. A missing, malformed, or wrong kind of key is refused with 401 before reaching the region.\n- name: personal-mcp-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format:\
  \ 'Authorization: Bearer dl_mcp_...'\n  key_prefix: dl_mcp_\n  applies_to: [Dataleap MCP Server]\n  endpoint: https://api.dataleap.ai/v1/mcp\n  owner: member\n  scoped: true\n  expiry_options: [30 days, 90 days (default), 1 year]\n  plan: every plan (admin scopes Agents, Budgets, Agent controls are Enterprise only)\n  www_authenticate: 'Bearer realm=\"dataleap-mcp\"'\n  source: https://docs.dataleap.ai/developer/mcp-server\noauth: none\noauth_note: '\"There''s no OAuth sign-in yet. Clients that only connect with OAuth, such as ChatGPT and Claude.ai connectors, can''t connect.\" (https://docs.dataleap.ai/developer/mcp-server)'\nkey_management:\n  revocation: permanent; revoked and expired keys move to Inactive keys\n  audit: each request records an admin_api_key_used activity in the Compliance API\n"
source_yaml_url: https://artifacts.apis.io/dataleap/authentication/dataleap-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agentic Automation
- Enterprise
- MCP
- Workflow Automation
- Compliance
---
