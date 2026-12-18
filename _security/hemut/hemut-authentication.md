---
anonymous_access: true
api_key_in: []
api_specs:
- filename: hemut-tools-api-openapi.yml
  format: yaml
  label: Hemut Tools API
  slug: hemut-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemut/openapi/hemut-tools-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Hemut Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hemut declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hemut
provider_slug: hemut
scheme_count: 1
schemes:
- applies_to:
  - https://hemut.com/api/tools/
  - https://hemut.com/mcp
  description_text: MCP server (read-only, no sign-in)
  name: anonymous
  type: none
slug: hemut-authentication
source_filename: hemut-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://hemut.com/skill.md\ndocs: https://hemut.com/skill.md\nnote: The only public API surface is the read-only website tools (https://hemut.com/openapi.json, no securitySchemes) and the\n  website MCP server at https://hemut.com/mcp, both documented as requiring no sign-in. Hemut states the Command product API\n  is not public and that the Command MCP server, which carriers sign in to for their own account data, is separate; its\n  authentication is not documented publicly.\nschemes:\n- type: none\n  name: anonymous\n  description_text: MCP server (read-only, no sign-in)\n  applies_to:\n  - https://hemut.com/api/tools/\n  - https://hemut.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/hemut/authentication/hemut-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trucking
- Transportation Management System
- Logistics
- Freight
- Dispatch
- Fleet Management
- Artificial Intelligence
---
