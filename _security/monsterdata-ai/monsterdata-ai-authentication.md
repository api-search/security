---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: MON$TER (MonsterData.ai) Authentication
name_suffix: Authentication
oauth_flows: []
overview: MON$TER (MonsterData.ai) declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MON$TER (MonsterData.ai)
provider_slug: monsterdata-ai
scheme_count: 1
schemes:
- applies_to:
  - https://monsterdata.ai/mcp
  - https://monsterdata.ai/a2a
  evidence: 'agents.md "How to reach MAX" table lists Auth: none for MCP, MCP with referral credit and A2A; server card authentication.required false; agent card securitySchemes {}.'
  name: none
  type: none
slug: monsterdata-ai-authentication
source_filename: monsterdata-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MON$TER authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://monsterdata.ai/agents.md\ndocs: https://monsterdata.ai/agents.md\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://monsterdata.ai/mcp\n  - https://monsterdata.ai/a2a\n  evidence: 'agents.md \"How to reach MAX\" table lists Auth: none for MCP, MCP with referral credit and A2A; server card authentication.required false; agent card securitySchemes {}.'\nnote: Owner/ambassador sign-in to The Bank is by phone (Max texts a Bank login); it is a human product login, not an API credential, and was not probed.\n"
source_yaml_url: https://artifacts.apis.io/monsterdata-ai/authentication/monsterdata-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Licensing
- Data Brokerage
- AI Training Data
- Alternative Data
- MCP
- A2A
- Agents
---
