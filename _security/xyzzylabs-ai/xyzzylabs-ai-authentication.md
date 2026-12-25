---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: xyzzy_labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: xyzzy_labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: xyzzy_labs
provider_slug: xyzzylabs-ai
scheme_count: 1
schemes:
- applies_to:
  - https://mcp.xyzzylabs.ai/tc39/mcp
  - https://mcp.xyzzylabs.ai/wasm/mcp
  description: The hosted MCP endpoints take anonymous requests. The tc39 docs say "No auth. Read-only + no execution = safe to host publicly." The wasm docs say "no auth, no secrets, no PII. The hosted endpoint is anonymous and IP-rate-limited."
  evidence:
  - https://mcp.xyzzylabs.ai/tc39/
  - https://mcp.xyzzylabs.ai/wasm/
  name: anonymous
  type: none
slug: xyzzylabs-ai-authentication
source_filename: xyzzylabs-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.xyzzylabs.ai/tc39/\ndocs: https://mcp.xyzzylabs.ai/tc39/getting-started\nschemes:\n- type: none\n  name: anonymous\n  description: The hosted MCP endpoints take anonymous requests. The tc39 docs say \"No auth. Read-only + no execution = safe to host publicly.\" The wasm docs say \"no auth, no secrets, no PII. The hosted endpoint is anonymous and IP-rate-limited.\"\n  applies_to:\n  - https://mcp.xyzzylabs.ai/tc39/mcp\n  - https://mcp.xyzzylabs.ai/wasm/mcp\n  evidence:\n  - https://mcp.xyzzylabs.ai/tc39/\n  - https://mcp.xyzzylabs.ai/wasm/\nnote: No OAuth, API key or token is documented. Local stdio use (npx tc39-mcp / npx wasm-mcp) also needs no credentials.\n"
source_yaml_url: https://artifacts.apis.io/xyzzylabs-ai/authentication/xyzzylabs-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Research
- Model Context Protocol
- MCP Servers
- Open Source
- JavaScript
- ECMAScript
- TC39
- WebAssembly
- AI Agents
---
