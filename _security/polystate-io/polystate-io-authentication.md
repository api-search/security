---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Polystate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Polystate declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Polystate
provider_slug: polystate-io
scheme_count: 2
schemes:
- applies_to: https://polystate-mcp-server.shy-surf-2fdf.workers.dev/mcp
  description: The MCP connector works with no account and no key within shared fair-use limits ("No account, no key" - polystate.io/connect).
  name: none
  type: none
- description: Optional Polystate API key sent as a bearer token; per the MCP registry entry it gives higher limits and direct checkout links. Free keys are created at https://polystate.io/developers (account required).
  format: Bearer {api_key}
  header: Authorization
  in: header
  key_prefix: psk_live_
  name: bearerApiKey
  required: false
  scheme: bearer
  type: http
slug: polystate-io-authentication
source_filename: polystate-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://registry.modelcontextprotocol.io/v0/servers?search=polystate\n- https://polystate.io/connect\n- https://polystate.io/llms.txt\ndocs: https://polystate.io/connect\nschemes:\n- name: none\n  type: none\n  applies_to: https://polystate-mcp-server.shy-surf-2fdf.workers.dev/mcp\n  description: The MCP connector works with no account and no key within shared fair-use limits (\"No account, no key\" - polystate.io/connect).\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer {api_key}\n  key_prefix: psk_live_\n  required: false\n  description: Optional Polystate API key sent as a bearer token; per the MCP registry entry it gives higher limits and direct\n    checkout links. Free keys are created at https://polystate.io/developers (account required).\nnote: 'No OAuth: /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server on the MCP host\
  \ returned\n  404 on 2026-12-25.'\n"
source_yaml_url: https://artifacts.apis.io/polystate-io/authentication/polystate-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Global Mobility
- Residency
- Immigration
- Tax
- Company Formation
- MCP
- AI Agents
---
