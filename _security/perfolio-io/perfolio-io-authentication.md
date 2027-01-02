---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Perfolio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perfolio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Perfolio
provider_slug: perfolio-io
scheme_count: 1
schemes:
- applies_to: https://perfolio.io/api/mcp
  description: Scoped and revocable tokens created in Settings -> Connections -> MCP server; pfl auth stores the token locally.
  format: pfl_live_<prefix:12>_<secret:32>
  name: Perfolio scoped token
  scheme: bearer
  scopes:
  - read:coverage
  - read:evidence
  - capture:write
  - read:plan
  - plan:write
  type: http
  where: Authorization header
slug: perfolio-io-authentication
source_filename: perfolio-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Perfolio authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://perfolio.io/api/mcp\n- https://perfolio.io/llms.txt\n- https://perfolio.io/platform/agents\ndocs: https://perfolio.io/platform/agents\nschemes:\n- type: http\n  scheme: bearer\n  name: Perfolio scoped token\n  format: pfl_live_<prefix:12>_<secret:32>\n  where: Authorization header\n  applies_to: https://perfolio.io/api/mcp\n  description: Scoped and revocable tokens created in Settings -> Connections -> MCP server; pfl auth stores the token locally.\n  scopes:\n  - read:coverage\n  - read:evidence\n  - capture:write\n  - read:plan\n  - plan:write\n"
source_yaml_url: https://artifacts.apis.io/perfolio-io/authentication/perfolio-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Career Development
- Performance Reviews
- Engineering Productivity
- MCP
- AI Agents
- CLI
---
