---
anonymous_access: true
api_key_in: []
api_specs:
- filename: oswave-io-agentapi-api-openapi.yml
  format: yaml
  label: Wave OS Agent API
  slug: oswave-io-agentapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oswave-io/openapi/oswave-io-agentapi-api-openapi.yml
auth_types:
- none
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wave OS Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wave OS secures its APIs with none and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Wave OS
provider_slug: oswave-io
scheme_count: 3
schemes:
- applies_to: Agent API v1 read-only tools (MCP agentMcp and REST agentApi) and the waveApi public endpoints
  name: none
  note: Agent API v1 (no key, read-only)
  type: none
- description: Optional token from auth_verify (24 h)
  lifetime: 24 h
  name: bearer
  non_interactive: true
  obtain: auth_challenge(address) -> personal_sign the exact message with your wallet (Theta chain 361) -> auth_verify(message, signature)
  required_for:
  - paid tools (v2)
  - bots_call (v3)
  - drafts (v2.1)
  - agent_profile
  scheme: bearer
  sources:
  - openapi/oswave-io-agent-api-openapi.yml
  - https://web.oswave.io/llms.txt
  type: http
- applies_to: https://wave-mcp-proxy-production.up.railway.app/mcp
  name: wave-bots-mcp-token
  obtain: Each user makes their own token in Wave OS Settings > MCP and gives it to their agent
  scheme: bearer
  sources:
  - https://web.oswave.io/agents
  - https://oswave.io/.well-known/mcp.json
  type: http
slug: oswave-io-authentication
source_filename: oswave-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://web.oswave.io/llms.txt\n- https://web.oswave.io/agents\n- openapi/oswave-io-agent-api-openapi.yml\ndocs: https://web.oswave.io/llms.txt\nsummary:\n  types:\n  - none\n  - http\nschemes:\n- name: none\n  type: none\n  applies_to: Agent API v1 read-only tools (MCP agentMcp and REST agentApi) and the waveApi public endpoints\n  note: Agent API v1 (no key, read-only)\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Optional token from auth_verify (24 h)\n  obtain: auth_challenge(address) -> personal_sign the exact message with your wallet (Theta chain 361) -> auth_verify(message, signature)\n  lifetime: 24 h\n  non_interactive: true\n  required_for:\n  - paid tools (v2)\n  - bots_call (v3)\n  - drafts (v2.1)\n  - agent_profile\n  sources:\n  - openapi/oswave-io-agent-api-openapi.yml\n  - https://web.oswave.io/llms.txt\n- name: wave-bots-mcp-token\n  type: http\n  scheme: bearer\n  applies_to: https://wave-mcp-proxy-production.up.railway.app/mcp\n\
  \  obtain: Each user makes their own token in Wave OS Settings > MCP and gives it to their agent\n  sources:\n  - https://web.oswave.io/agents\n  - https://oswave.io/.well-known/mcp.json\n"
source_yaml_url: https://artifacts.apis.io/oswave-io/authentication/oswave-io-authentication.yml
summary_line: none/http · 3 schemes
tags:
- Company
- AI Agents
- Blockchain
- MCP
- Theta
- AI Memory
- Bots
- Web3
---
