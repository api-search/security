---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hue-openapi-generated.yml
  format: yaml
  label: Hue API
  slug: hue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hue/openapi/_ae-authored/hue-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hue Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hue declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Hue
provider_slug: hue
scheme_count: 2
schemes:
- applies_to:
  - REST API https://app.hue.run/api/v1
  - OTLP ingest
  - Hue MCP server https://mcp.hue.run/mcp
  description: Project (service) API keys created in Settings -> API keys. Key types documented are Read and Read and write (the default); legacy Tracing only, Tracing and evaluations and Source capture (legacy) keys cannot read project data through MCP. SDKs and CLI read HUE_API_KEY; MCP client configs use HUE_MCP_KEY.
  env_vars:
  - HUE_API_KEY
  - HUE_MCP_KEY
  header: 'Authorization: Bearer <project key>'
  key_types:
  - Read
  - Read and write
  - Tracing only (legacy)
  - Tracing and evaluations (legacy)
  - Source capture (legacy)
  name: project-key
  scheme: bearer
  type: http
- applies_to:
  - Hue MCP server https://mcp.hue.run/mcp
  description: '"Sign in with Hue" OAuth for MCP clients, with dynamic client registration; protected-resource metadata at https://mcp.hue.run/.well-known/oauth-protected-resource/mcp. Connections reach an organization''s active projects within the user''s role and can be pinned to one project (?project= / X-Hue-MCP-Project).'
  discovery: https://mcp.hue.run/.well-known/oauth-protected-resource/mcp
  name: mcp-oauth
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: hue-authentication
source_filename: hue-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.hue.run/agents/mcp-server.md\ndocs: https://docs.hue.run/agents/mcp-server.md\nsee_also:\n- https://docs.hue.run/sdks/cli.md\n- https://docs.hue.run/quickstart.md\nschemes:\n- name: project-key\n  type: http\n  scheme: bearer\n  applies_to: [REST API https://app.hue.run/api/v1, OTLP ingest, Hue MCP server https://mcp.hue.run/mcp]\n  header: 'Authorization: Bearer <project key>'\n  description: Project (service) API keys created in Settings -> API keys. Key types documented are Read and Read and write (the default); legacy Tracing only, Tracing and evaluations and Source capture (legacy) keys cannot read project data through MCP. SDKs and CLI read HUE_API_KEY; MCP client configs use HUE_MCP_KEY.\n  key_types: [Read, Read and write, Tracing only (legacy), Tracing and evaluations (legacy), Source capture (legacy)]\n  env_vars: [HUE_API_KEY, HUE_MCP_KEY]\n- name: mcp-oauth\n  type: oauth2\n  applies_to: [Hue MCP server\
  \ https://mcp.hue.run/mcp]\n  description: '\"Sign in with Hue\" OAuth for MCP clients, with dynamic client registration; protected-resource metadata at https://mcp.hue.run/.well-known/oauth-protected-resource/mcp. Connections reach an organization''s active projects within the user''s role and can be pinned to one project (?project= / X-Hue-MCP-Project).'\n  discovery: https://mcp.hue.run/.well-known/oauth-protected-resource/mcp\n  scopes: [mcp:read, mcp:write]\nnotes: Derive script found only the generated spec's bearer scheme; docs read for detail. The OpenAPI is AE-generated from docs, not provider-published.\n"
source_yaml_url: https://artifacts.apis.io/hue/authentication/hue-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Simulation
- Evaluations
- Testing
- Observability
- MCP
---
