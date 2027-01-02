---
anonymous_access: true
api_key_in: []
api_specs:
- filename: skillssafe-com-meta-api-openapi.yml
  format: yaml
  label: SkillsSafe Meta API
  slug: skillssafe-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillssafe-com/openapi/skillssafe-com-meta-api-openapi.yml
- filename: skillssafe-com-reports-api-openapi.yml
  format: yaml
  label: SkillsSafe Reports API
  slug: skillssafe-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillssafe-com/openapi/skillssafe-com-reports-api-openapi.yml
- filename: skillssafe-com-scanning-api-openapi.yml
  format: yaml
  label: SkillsSafe Scanning API
  slug: skillssafe-com-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillssafe-com/openapi/skillssafe-com-scanning-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SkillsSafe Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkillsSafe declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SkillsSafe
provider_slug: skillssafe-com
scheme_count: 1
schemes:
- applies_to:
  - REST API https://skillssafe.com/api/v1
  - MCP server https://skillssafe.com/api/mcp
  description: No authentication. "All limits are per IP address. No API key is required." The OpenAPI declares no securitySchemes.
  type: none
slug: skillssafe-com-authentication
source_filename: skillssafe-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skillssafe.com/llms-full.txt\ndocs: https://skillssafe.com/en/api-docs\nschemes:\n- type: none\n  description: No authentication. \"All limits are per IP address. No API key is required.\" The OpenAPI declares no securitySchemes.\n  applies_to:\n  - REST API https://skillssafe.com/api/v1\n  - MCP server https://skillssafe.com/api/mcp\nidentification: Callers are identified only by IP address for rate limiting.\n"
source_yaml_url: https://artifacts.apis.io/skillssafe-com/authentication/skillssafe-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Security
- Agent Skills
- MCP
- Prompt Injection
- Scanning
---
