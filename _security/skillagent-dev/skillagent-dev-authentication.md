---
anonymous_access: true
api_key_in: []
api_specs:
- filename: skillagent-dev-ai-api-openapi.yml
  format: yaml
  label: SkillAgent AI API
  slug: skillagent-dev-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-ai-api-openapi.yml
- filename: skillagent-dev-badge-api-openapi.yml
  format: yaml
  label: SkillAgent Badge API
  slug: skillagent-dev-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-badge-api-openapi.yml
- filename: skillagent-dev-health-api-openapi.yml
  format: yaml
  label: SkillAgent Health API
  slug: skillagent-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-health-api-openapi.yml
- filename: skillagent-dev-skills-api-openapi.yml
  format: yaml
  label: SkillAgent Skills API
  slug: skillagent-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-skills-api-openapi.yml
- filename: skillagent-dev-trending-api-openapi.yml
  format: yaml
  label: SkillAgent Trending API
  slug: skillagent-dev-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-trending-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SkillAgent Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkillAgent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SkillAgent
provider_slug: skillagent-dev
scheme_count: 1
schemes:
- description: Every public endpoint accepts anonymous requests. "No API keys, bearer tokens or cookies are issued to agents or required from them." The MCP server at https://skillagent.dev/mcp is anonymous too.
  name: anonymous
  type: none
slug: skillagent-dev-authentication
source_filename: skillagent-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skillagent.dev/auth.md\ndocs: https://skillagent.dev/auth.md\nschemes:\n- type: none\n  name: anonymous\n  description: \"Every public endpoint accepts anonymous requests. \\\"No API keys, bearer tokens or cookies are issued to agents or required from them.\\\" The MCP server at https://skillagent.dev/mcp is anonymous too.\"\nregistration: \"None. There is no agent registration or provisioning endpoint, and none is needed: every public endpoint accepts anonymous requests.\"\naccess_control: Access is limited per client IP instead of per credential.\nnot_available_to_agents:\n- /api/submit requires a signed-in GitHub user session in a browser.\n- /api/claim and the author dashboards under /creator/{owner}/dashboard require the page owner's own GitHub browser session.\n- Indexing endpoints are internal and authenticated by a server-side secret.\nnote: The OpenAPI (openapi.json) declares no securitySchemes, consistent\
  \ with the anonymous-only policy.\n"
source_yaml_url: https://artifacts.apis.io/skillagent-dev/authentication/skillagent-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Developer Tools
- Directory
- Search
---
