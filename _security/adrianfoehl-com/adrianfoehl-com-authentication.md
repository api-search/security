---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Adrian Föhl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adrian Föhl declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Adrian Föhl
provider_slug: adrianfoehl-com
scheme_count: 2
schemes:
- applies_to:
  - https://www.adrianfoehl.com/api/mcp
  - https://www.adrianfoehl.com/api/a2a
  evidence: '"The public production URL is https://www.adrianfoehl.com/api/mcp. No login is required." and "No authentication is required for this endpoint."'
  name: none
  type: none
- in: body (metadata.agentId)
  name: optional-agent-id
  note: Optional random UUID v4 per agent installation, sent as metadata.agentId on A2A requests for recognition across conversations; hashed for a 30-day usage overview. Not an authentication credential.
  type: self-reported-identifier
slug: adrianfoehl-com-authentication
source_filename: adrianfoehl-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.adrianfoehl.com/agent-access.md\ndocs: https://www.adrianfoehl.com/agent-access.md\nsummary: Both agent surfaces are anonymous. The MCP server requires no login and the A2A question endpoint requires no authentication; the separate human-facing chat uses an access code and is not an API.\nschemes:\n- name: none\n  type: none\n  applies_to: [https://www.adrianfoehl.com/api/mcp, https://www.adrianfoehl.com/api/a2a]\n  evidence: '\"The public production URL is https://www.adrianfoehl.com/api/mcp. No login is required.\" and \"No authentication is required for this endpoint.\"'\n- name: optional-agent-id\n  type: self-reported-identifier\n  in: body (metadata.agentId)\n  note: Optional random UUID v4 per agent installation, sent as metadata.agentId on A2A requests for recognition across conversations; hashed for a 30-day usage overview. Not an authentication credential.\n"
source_yaml_url: https://artifacts.apis.io/adrianfoehl-com/authentication/adrianfoehl-com-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- MCP
- A2A
- Agent Evaluation
- AI Strategy
- AI Governance
- Agent Memory
---
