---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Ziv's Lab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ziv's Lab declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ziv's Lab
provider_slug: thezivlab-co-il
scheme_count: 2
schemes:
- evidence: 'llms.txt: "MCP server: https://thezivlab.co.il/mcp (MCP, Streamable HTTP, no auth)"; initialize and tools/list answered HTTP 200 without credentials on 2026-12-24.'
  surface: MCP (https://thezivlab.co.il/mcp)
  type: none
- evidence: The agent card at https://thezivlab.co.il/.well-known/agent-card.json carries no securitySchemes or security keys.
  surface: A2A JSON-RPC (https://thezivlab.co.il/a2a)
  type: none
slug: thezivlab-co-il-authentication
source_filename: thezivlab-co-il-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://thezivlab.co.il/llms.txt\ndocs: https://thezivlab.co.il/llms.txt\nsummary: Both agent surfaces are open. The MCP server is documented as needing no authentication, and the A2A agent card declares no security schemes.\nschemes:\n- type: none\n  surface: MCP (https://thezivlab.co.il/mcp)\n  evidence: 'llms.txt: \"MCP server: https://thezivlab.co.il/mcp (MCP, Streamable HTTP, no auth)\"; initialize and tools/list answered HTTP 200 without credentials on 2026-12-24.'\n- type: none\n  surface: A2A JSON-RPC (https://thezivlab.co.il/a2a)\n  evidence: The agent card at https://thezivlab.co.il/.well-known/agent-card.json carries no securitySchemes or security keys.\n"
source_yaml_url: https://artifacts.apis.io/thezivlab-co-il/authentication/thezivlab-co-il-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- A2A
- Israel
- Tax
- Community
---
