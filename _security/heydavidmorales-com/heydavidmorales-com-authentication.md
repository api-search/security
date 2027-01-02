---
anonymous_access: true
api_key_in: []
api_specs:
- filename: heydavidmorales-com-index-md-api-openapi.yml
  format: yaml
  label: David Morales Index.md API
  slug: heydavidmorales-com-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heydavidmorales-com/openapi/heydavidmorales-com-index-md-api-openapi.yml
- filename: heydavidmorales-com-mcp-api-openapi.yml
  format: yaml
  label: David Morales MCP API
  slug: heydavidmorales-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heydavidmorales-com/openapi/heydavidmorales-com-mcp-api-openapi.yml
- filename: heydavidmorales-com-profile-json-api-openapi.yml
  format: yaml
  label: David Morales Profile.json API
  slug: heydavidmorales-com-profile-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heydavidmorales-com/openapi/heydavidmorales-com-profile-json-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: David Morales Authentication
name_suffix: Authentication
oauth_flows: []
overview: David Morales declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: David Morales
provider_slug: heydavidmorales-com
scheme_count: 2
schemes:
- applies_to:
  - REST
  - MCP
  - A2A
  - OJCP MCP
  evidence: https://heydavidmorales.com/openapi.json
  name: none
  type: none
- description: Optional request signing by calling agents (Web Bot Auth); the site publishes its own signing keys at /.well-known/http-message-signatures-directory.
  evidence: https://heydavidmorales.com/agents.md
  name: web-bot-auth
  required: false
  type: http-message-signatures
slug: heydavidmorales-com-authentication
source_filename: heydavidmorales-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://heydavidmorales.com/openapi.json\n- https://heydavidmorales.com/.well-known/mcp/server-card.json\n- https://heydavidmorales.com/llms.txt\ndocs: https://heydavidmorales.com/connect\nsummary: Every surface is public and anonymous. The OpenAPI declares no securitySchemes and says \"No authentication.\"; the MCP server card states authentication.required false; llms.txt says \"no login exists\". The A2A agent card is signed (ES256) for verification by callers, and agents that sign requests with Web Bot Auth get push notifications, but neither is required to call.\nschemes:\n- name: none\n  type: none\n  applies_to: [REST, MCP, A2A, OJCP MCP]\n  evidence: https://heydavidmorales.com/openapi.json\n- name: web-bot-auth\n  type: http-message-signatures\n  required: false\n  description: Optional request signing by calling agents (Web Bot Auth); the site publishes its own signing keys at /.well-known/http-message-signatures-directory.\n\
  \  evidence: https://heydavidmorales.com/agents.md\n"
source_yaml_url: https://artifacts.apis.io/heydavidmorales-com/authentication/heydavidmorales-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Contact Center
- Staffing
- Remote Work
- Job
- MCP
- A2A
- AI Agents
- Portfolio
---
