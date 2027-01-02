---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: aquex.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: aquex.ai declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: aquex.ai
provider_slug: aquex-ai
scheme_count: 3
schemes:
- applies_to: https://oods-foundry.com/mcp
  evidence: https://oods-foundry.com/terms.md
  name: none
  type: none
- applies_to: https://tracelab.aquex.ai
  device_url: https://tracelab.aquex.ai/device
  evidence: https://github.com/kneelinghorse/TraceLab/tree/main/packages/tracelab-mcp#readme
  flow: device_code
  name: TraceLab device authorization
  standard: RFC 8628
  type: oauth2
- applies_to: https://reasonbook.ai
  evidence: https://reasonbook.ai/docs/security
  name: Reasonbook dashboard account (optional)
  type: account
slug: aquex-ai-authentication
source_filename: aquex-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: aquex.ai authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://oods-foundry.com/terms.md; https://github.com/kneelinghorse/TraceLab/tree/main/packages/tracelab-mcp#readme;\n  https://reasonbook.ai/docs/security\nsummary: OODS Foundry hosted MCP needs no account or key. The TraceLab MCP adapter authenticates to tracelab.aquex.ai\n  with an RFC 8628 device-authorization flow (or an environment credential). Reasonbook runs locally with no account;\n  an optional reasonbook.ai dashboard account is linked through the rbook_auth tool.\nschemes:\n- name: none\n  type: none\n  applies_to: https://oods-foundry.com/mcp\n  evidence: https://oods-foundry.com/terms.md\n- name: TraceLab device authorization\n  type: oauth2\n  flow: device_code\n  standard: RFC 8628\n  applies_to: https://tracelab.aquex.ai\n  device_url: https://tracelab.aquex.ai/device\n  evidence: https://github.com/kneelinghorse/TraceLab/tree/main/packages/tracelab-mcp#readme\n- name: Reasonbook\
  \ dashboard account (optional)\n  type: account\n  applies_to: https://reasonbook.ai\n  evidence: https://reasonbook.ai/docs/security\n"
source_yaml_url: https://artifacts.apis.io/aquex-ai/authentication/aquex-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Design Systems
- AI Agents
- MCP
- Developer Tools
- Product Design
- Research
---
