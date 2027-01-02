---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Agent Blueprint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Blueprint declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Agent Blueprint
provider_slug: agentblueprint-ai
scheme_count: 2
schemes:
- applies_to: https://agentblueprint.ai/mcp
  description: 'Remote MCP server: no sign-in, read-only, keeps nothing.'
  name: none
  type: none
- applies_to: client API at https://app.agentblueprint.ai via the agentblueprint CLI / local MCP server
  description: Personal API token created at Settings > API Tokens (https://app.agentblueprint.ai/settings/api-tokens), shown once; supplied via --token, AGENT_BLUEPRINT_API_KEY, or agentblueprint login. Issued to client teams with an engagement.
  env: AGENT_BLUEPRINT_API_KEY
  name: api-token
  type: apiKey
slug: agentblueprint-ai-authentication
source_filename: agentblueprint-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Agent Blueprint authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://github.com/agent-blueprint/mcp-server/blob/main/README.md; https://agentblueprint.ai/llms.txt\nschemes:\n- name: none\n  type: none\n  applies_to: https://agentblueprint.ai/mcp\n  description: 'Remote MCP server: no sign-in, read-only, keeps nothing.'\n- name: api-token\n  type: apiKey\n  applies_to: client API at https://app.agentblueprint.ai via the agentblueprint CLI / local MCP server\n  description: Personal API token created at Settings > API Tokens (https://app.agentblueprint.ai/settings/api-tokens), shown once; supplied via --token, AGENT_BLUEPRINT_API_KEY, or agentblueprint login. Issued to client teams with an engagement.\n  env: AGENT_BLUEPRINT_API_KEY\nonboarding: Access is by request; self-serve signup is closed (https://agentblueprint.ai/llms.txt).\n"
source_yaml_url: https://artifacts.apis.io/agentblueprint-ai/authentication/agentblueprint-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Business Case
- Cost Estimation
- Agent Governance
- Software-as-a-Service
---
