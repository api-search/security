---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hypercubic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hypercubic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hypercubic
provider_slug: hypercubic
scheme_count: 1
schemes:
- description: The first time an MCP client reaches a connection, Hopper shows a pairing card in the Agent pane; the user chooses Read-only, Ask for approval, or Don't allow. "The tool can't choose its own level." Pairings persist across restarts and can be removed in Settings → Agents → MCP server.
  name: local-mcp-pairing
  network: listens only on 127.0.0.1; address written to ~/.hopper/mcp.json
  type: other
slug: hypercubic-authentication
source_filename: hypercubic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.hypercubic.ai/using-hopper/mcp\ndocs: https://docs.hypercubic.ai/using-hopper/mcp\nsummary: No hosted API. The local Hopper MCP server listens only on 127.0.0.1 and authorizes each MCP client by an in-app pairing per mainframe connection; no API key or OAuth is documented for it.\nschemes:\n- name: local-mcp-pairing\n  type: other\n  description: 'The first time an MCP client reaches a connection, Hopper shows a pairing card in the Agent pane; the user chooses Read-only, Ask for approval, or Don''t allow. \"The tool can''t choose its own level.\" Pairings persist across restarts and can be removed in Settings → Agents → MCP server.'\n  network: listens only on 127.0.0.1; address written to ~/.hopper/mcp.json\n"
source_yaml_url: https://artifacts.apis.io/hypercubic/authentication/hypercubic-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Mainframe
- COBOL
- Modernization
- Artificial Intelligence
- AI Agents
- z/OS
- Developer Tools
- Legacy Systems
---
