---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Evas Designs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Evas Designs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Evas Designs
provider_slug: evasdesigns-in
scheme_count: 1
schemes:
- applies_to:
  - https://evasdesigns.in/a2a/
  - https://evasdesigns.in/mcp/
  evidence:
  - https://evasdesigns.in/agent-access/
  - https://evasdesigns.in/.well-known/agent-card.json
  - https://evasdesigns.in/api/v1/manifest.json
  type: none
slug: evasdesigns-in-authentication
source_filename: evasdesigns-in-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://evasdesigns.in/agent-access/\ndocs: https://evasdesigns.in/agent-access/\nsummary: No authentication. The agent-access page states \"No API key, no authentication, all read-only\"; the A2A agent card\n  declares empty securitySchemes and security, the manifest says authentication \"none\", and the MCP endpoint answered initialize\n  and tools/list without credentials.\nschemes:\n- type: none\n  applies_to:\n  - https://evasdesigns.in/a2a/\n  - https://evasdesigns.in/mcp/\n  evidence:\n  - https://evasdesigns.in/agent-access/\n  - https://evasdesigns.in/.well-known/agent-card.json\n  - https://evasdesigns.in/api/v1/manifest.json\n"
source_yaml_url: https://artifacts.apis.io/evasdesigns-in/authentication/evasdesigns-in-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Interior Design
- Architecture
- Construction
- Home Renovation
- A2A
- MCP
- AI Agents
- India
---
