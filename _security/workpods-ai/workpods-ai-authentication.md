---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: WorkPods.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: WorkPods.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WorkPods.ai
provider_slug: workpods-ai
scheme_count: 1
schemes:
- applies_to: https://mcp.workpods.ai/mcp
  description: The same checks run as a hosted MCP server at `https://mcp.workpods.ai/mcp`, with no account and no key.
  name: anonymous
  type: none
slug: workpods-ai-authentication
source_filename: workpods-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://workpods.ai/tools/agent-ready.md\ndocs: https://workpods.ai/tools/agent-ready\nschemes:\n- type: none\n  name: anonymous\n  description: The same checks run as a hosted MCP server at `https://mcp.workpods.ai/mcp`, with no account and no key.\n  applies_to: https://mcp.workpods.ai/mcp\nnotes:\n- The server card (https://mcp.workpods.ai/mcp/server-card) describes the server as \"No account needed.\"\n- Paid data features in the browser extension use the user's own third-party keys (DataForSEO, Cloro, Anthropic, OpenAI, Gemini), stored encrypted on the device; these are not WorkPods credentials.\n- contract_discovery (pre-flight, 2026-12-24) observed https://api.workpods.ai/mcp answering 401 (control path 404); that host is not documented and its auth scheme is unknown.\n"
source_yaml_url: https://artifacts.apis.io/workpods-ai/authentication/workpods-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI SEO
- Generative Engine Optimization
- Answer Engine Optimization
- Agent Experience
- Model Context Protocol
- Agent Readiness
- Search Engine Optimization
---
