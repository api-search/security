---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Doriku Authentication
name_suffix: Authentication
oauth_flows: []
overview: Doriku declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Doriku
provider_slug: doriku-io
scheme_count: 1
schemes:
- applies_to:
  - rest
  - mcp
  evidence:
  - https://github.com/doriku-io/doriku.cli/blob/HEAD/README.md
  - https://registry.modelcontextprotocol.io/v0/servers?search=doriku
  header: Authorization
  key_prefix: drk_live_
  name: bearerApiKey
  obtain: Sign in at https://doriku.io/console/login and create an API key
  scheme: bearer
  type: http
slug: doriku-io-authentication
source_filename: doriku-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://github.com/doriku-io/doriku.cli/blob/HEAD/README.md\ndocs: https://doriku.io/docs\nsummary: Doriku's REST API (https://api.doriku.io/api/v1) and remote MCP server (https://api.doriku.io/mcp) authenticate with a bearer API key created in the Doriku console; keys are prefixed drk_live_ (registry format \"Bearer drk_*\").\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  key_prefix: drk_live_\n  obtain: Sign in at https://doriku.io/console/login and create an API key\n  applies_to: [rest, mcp]\n  evidence:\n  - https://github.com/doriku-io/doriku.cli/blob/HEAD/README.md\n  - https://registry.modelcontextprotocol.io/v0/servers?search=doriku\n"
source_yaml_url: https://artifacts.apis.io/doriku-io/authentication/doriku-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- MCP
- Task Management
- Developer Tools
- Orchestration
- Governance
- Coding Agents
---
