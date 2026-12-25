---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: DRYL Components Authentication
name_suffix: Authentication
oauth_flows: []
overview: DRYL Components declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DRYL Components
provider_slug: dryl-dev
scheme_count: 1
schemes:
- applies_to: https://components.dryl.dev/mcp
  description: DRYL runs a read-only MCP server at https://components.dryl.dev/mcp (Streamable HTTP, no key).
  name: none
  type: none
slug: dryl-dev-authentication
source_filename: dryl-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://components.dryl.dev/llms.txt\nschemes:\n- name: none\n  type: none\n  applies_to: https://components.dryl.dev/mcp\n  description: DRYL runs a read-only MCP server at https://components.dryl.dev/mcp (Streamable HTTP, no key).\nnote: No REST/OpenAPI surface. The separate DRYL Bot MCP server (discordbot.dryl.dev/mcp) is documented in apis.yml\n  as requiring a Bearer key prefixed dryl_mcp_; not read further by this module.\n"
source_yaml_url: https://artifacts.apis.io/dryl-dev/authentication/dryl-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Blazor
- UI Components
- .NET
- Open Source
- Artificial Intelligence
- AI Agents
---
