---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fluid CRM Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fluid CRM declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fluid CRM
provider_slug: fluidcrm-io
scheme_count: 2
schemes:
- applies_to: REST API https://api.fluidcrm.io/v1
  description: Every request needs the workspace API key in the Authorization header. The workspace is derived from the key; never send a workspace id.
  format: 'Authorization: Bearer fl_live_your_api_key_here'
  header: Authorization
  in: header
  key_prefix: fl_live_
  name: workspaceApiKey
  notes:
  - Lost keys cannot be recovered and must be regenerated.
  - Use separate keys for different integrations so you can revoke individually.
  provisioning: Integrations, then the API tab. Only workspace owners can create and revoke keys.
  scheme: bearer
  type: http
- applies_to: Remote MCP server https://mcp.fluidcrm.io/mcp
  description: AI assistants connect by browser sign-in to Fluid (email or Google) and an Allow consent screen; no API key to copy. A key named "MCP connector" then appears under Settings -> API keys and revoking it cuts the connection.
  docs: https://fluid-crm.gitbook.io/fluid-crm-docs/features/claude-chatgpt-and-mcp
  name: mcpOAuth
  type: oauth2
slug: fluidcrm-io-authentication
source_filename: fluidcrm-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.fluidcrm.io/api-docs\ndocs: https://fluid-crm.gitbook.io/fluid-crm-docs/features/api-and-webhooks\nname: Fluid CRM authentication\nschemes:\n- name: workspaceApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer fl_live_your_api_key_here'\n  key_prefix: fl_live_\n  applies_to: REST API https://api.fluidcrm.io/v1\n  description: Every request needs the workspace API key in the Authorization header. The workspace is derived from the key; never send a workspace id.\n  provisioning: 'Integrations, then the API tab. Only workspace owners can create and revoke keys.'\n  notes:\n  - Lost keys cannot be recovered and must be regenerated.\n  - Use separate keys for different integrations so you can revoke individually.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: Remote MCP server https://mcp.fluidcrm.io/mcp\n  description: AI assistants connect by browser sign-in\
  \ to Fluid (email or Google) and an Allow consent screen; no API key to copy. A key named \"MCP connector\" then appears under Settings -> API keys and revoking it cuts the connection.\n  docs: https://fluid-crm.gitbook.io/fluid-crm-docs/features/claude-chatgpt-and-mcp\nwebhook_signing:\n  header: X-Fluid-Signature\n  format: sha256=<hex> HMAC of the raw body\n  optional_auth_header: 'Authorization: Bearer <value> (only if configured)'\n"
source_yaml_url: https://artifacts.apis.io/fluidcrm-io/authentication/fluidcrm-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CRM
- Sales
- Sales Pipeline
- MCP
- AI Assistants
- Webhooks
- Small Business
---
