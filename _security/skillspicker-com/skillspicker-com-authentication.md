---
anonymous_access: true
api_key_in: []
api_specs:
- filename: skillspicker-com-recommend-api-openapi.yml
  format: yaml
  label: SkillsPicker Recommend API
  slug: skillspicker-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillspicker-com/openapi/skillspicker-com-recommend-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SkillsPicker Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkillsPicker declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SkillsPicker
provider_slug: skillspicker-com
scheme_count: 1
schemes:
- applies_to:
  - MCP server https://skillspicker.com/mcp
  - GET https://skillspicker.com/api/recommend
  evidence: 'MCP server page: "Transport: Streamable HTTP. Auth: none. Read-only." The OpenAPI declares no securitySchemes and no security requirement.'
  type: none
slug: skillspicker-com-authentication
source_filename: skillspicker-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skillspicker.com/mcp-server/\ndocs: https://skillspicker.com/mcp-server/\nname: SkillsPicker authentication\nschemes:\n- type: none\n  applies_to:\n  - MCP server https://skillspicker.com/mcp\n  - GET https://skillspicker.com/api/recommend\n  evidence: 'MCP server page: \"Transport: Streamable HTTP. Auth: none. Read-only.\" The OpenAPI declares no securitySchemes and no security requirement.'\nnote: The paid curated list is reopened with a license key on the website (pricing page \"Reopen later with a license key\"); that key is a purchase credential, not an API credential.\n"
source_yaml_url: https://artifacts.apis.io/skillspicker-com/authentication/skillspicker-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Agent Skills
- AI Coding Agents
- Developer Tools
- MCP
- Claude Code
---
