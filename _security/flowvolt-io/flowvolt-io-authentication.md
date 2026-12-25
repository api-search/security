---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Warden Authentication
name_suffix: Authentication
oauth_flows: []
overview: Warden secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Warden
provider_slug: flowvolt-io
scheme_count: 1
schemes:
- applies_to: https://warden.flowvolt.io/mcp
  description: Bearer wk_... — per-tenant API key issued in your Warden workspace.
  header: Authorization
  in: header
  key_prefix: wk_
  name: bearerApiKey
  required: true
  scheme: bearer
  sources:
  - https://registry.modelcontextprotocol.io/v0/servers?search=warden
  type: http
slug: flowvolt-io-authentication
source_filename: flowvolt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://registry.modelcontextprotocol.io/v0/servers?search=warden\nnote: Warden publishes no documentation site that answers (warden.flowvolt.io and flowvolt.io return Vercel DEPLOYMENT_NOT_FOUND 404 on 2026-12-25). The only auth statement the provider publishes is the remotes[].headers block of its official MCP Registry entry io.github.Larshiensch99/warden (registry returned 200). That statement is quoted here and the endpoint was not called.\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: wk_\n  description: \"Bearer wk_... \\u2014 per-tenant API key issued in your Warden workspace.\"\n  required: true\n  applies_to: https://warden.flowvolt.io/mcp\n  sources:\n  - https://registry.modelcontextprotocol.io/v0/servers?search=warden\n"
source_yaml_url: https://artifacts.apis.io/flowvolt-io/authentication/flowvolt-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Agents
- Agent Governance
- Audit Logging
- Compliance
- EU AI Act
- MCP
---
