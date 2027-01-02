---
anonymous_access: true
api_key_in: []
api_specs:
- filename: skill-history-com-chart-api-openapi.yml
  format: yaml
  label: skill-history.com Chart API
  slug: skill-history-com-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skill-history-com/openapi/skill-history-com-chart-api-openapi.yml
- filename: skill-history-com-skill-history-com-api-api-openapi.yml
  format: yaml
  label: skill-history.com Skill History.com API
  slug: skill-history-com-skill-history-com-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skill-history-com/openapi/skill-history-com-skill-history-com-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: skill-history.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: skill-history.com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: skill-history.com
provider_slug: skill-history-com
scheme_count: 1
schemes:
- description: 'No authentication. The OpenAPI contract declares no securitySchemes; the MCP server is documented as "Transport: Streamable HTTP (stateless, no auth required)" and the homepage says "free, no signup, no tokens".'
  evidence:
  - https://skill-history.com/llms.txt
  - https://skill-history.com/
  - https://skill-history.com/api/openapi.json
  type: none
slug: skill-history-com-authentication
source_filename: skill-history-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: skill-history.com authentication\ngenerated: '2026-11-30'\nmethod: searched\nsource: https://skill-history.com/llms.txt\ndocs: https://skill-history.com/llms.txt\nschemes:\n- type: none\n  description: >-\n    No authentication. The OpenAPI contract declares no securitySchemes; the MCP server is documented as \"Transport: Streamable HTTP (stateless, no auth required)\" and the homepage says \"free, no signup, no tokens\".\n  evidence:\n  - https://skill-history.com/llms.txt\n  - https://skill-history.com/\n  - https://skill-history.com/api/openapi.json\nnote: Unauthenticated GETs to /{handle}/{slug} (Accept application/json) and /api/search answered 200 on 2026-11-30. The llms.txt mentions GitHub OAuth only for mapping an author handle to a GitHub username in the web app, not for API access; that flow was not exercised.\n"
source_yaml_url: https://artifacts.apis.io/skill-history-com/authentication/skill-history-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Agent Skills
- Analytics
- Claw Hub
- Download Statistics
- Badges
- Charts
- MCP
- Open Source
---
