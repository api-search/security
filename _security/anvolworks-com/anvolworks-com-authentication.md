---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Anvol Works Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anvol Works declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Anvol Works
provider_slug: anvolworks-com
scheme_count: 2
schemes:
- applies_to:
  - https://anvolworks.com/find/mcp
  - https://anvolworks.com/mcp
  - https://anvolworks.com/games/mcp
  - https://anvolworks.com/3d-models/mcp
  - https://anvolworks.com/agent-check/mcp
  description: 'Anonymous access. llms.txt: "MCP server (streamable HTTP, no key)"; Find Buyers: "No account and no key". Verified: initialize and tools/list returned 200 with no credentials on 2026-12-24.'
  name: none
  type: none
- description: Paid products issue a key passed as a tool argument (find-buyers read_watch `key`; mcp-server-check read_report / test_tool_result `key`), per the published tools/list inputSchemas. Not an HTTP auth scheme.
  name: watch-or-report-key
  type: tool-argument
slug: anvolworks-com-authentication
source_filename: anvolworks-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://anvolworks.com/llms.txt\n- https://anvolworks.com/find/\ndocs: https://anvolworks.com/find/\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://anvolworks.com/find/mcp\n  - https://anvolworks.com/mcp\n  - https://anvolworks.com/games/mcp\n  - https://anvolworks.com/3d-models/mcp\n  - https://anvolworks.com/agent-check/mcp\n  description: 'Anonymous access. llms.txt: \"MCP server (streamable HTTP, no key)\"; Find Buyers: \"No account and\n    no key\". Verified: initialize and tools/list returned 200 with no credentials on 2026-12-24.'\n- name: watch-or-report-key\n  type: tool-argument\n  description: Paid products issue a key passed as a tool argument (find-buyers read_watch `key`; mcp-server-check\n    read_report / test_tool_result `key`), per the published tools/list inputSchemas. Not an HTTP auth scheme.\n"
source_yaml_url: https://artifacts.apis.io/anvolworks-com/authentication/anvolworks-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Social Listening
- Lead Generation
- Sound Effects
- 3D Models
- AI Agents
- Developer Tools
---
