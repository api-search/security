---
anonymous_access: true
api_key_in: []
api_specs:
- filename: skillsandagents-co-agents-api-openapi.yml
  format: yaml
  label: Skills & Agents Agents API
  slug: skillsandagents-co-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-agents-api-openapi.yml
- filename: skillsandagents-co-index-json-api-openapi.yml
  format: yaml
  label: Skills & Agents Index.json API
  slug: skillsandagents-co-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-index-json-api-openapi.yml
- filename: skillsandagents-co-plugins-api-openapi.yml
  format: yaml
  label: Skills & Agents Plugins API
  slug: skillsandagents-co-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-plugins-api-openapi.yml
- filename: skillsandagents-co-search-api-openapi.yml
  format: yaml
  label: Skills & Agents Search API
  slug: skillsandagents-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-search-api-openapi.yml
- filename: skillsandagents-co-skills-api-openapi.yml
  format: yaml
  label: Skills & Agents Skills API
  slug: skillsandagents-co-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-skills-api-openapi.yml
- filename: skillsandagents-co-well-known-api-openapi.yml
  format: yaml
  label: Skills & Agents .well Known API
  slug: skillsandagents-co-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Skills & Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skills & Agents declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skills & Agents
provider_slug: skillsandagents-co
scheme_count: 2
schemes:
- applies_to: Catalog API (https://skillsandagents.co) -- the OpenAPI declares no securitySchemes and states "No auth required."
  evidence: https://skillsandagents.co/openapi.json
  name: none
  type: none
- applies_to: Catalog MCP endpoint https://app.skillsandagents.co/catalog/mcp
  authorization_servers:
  - https://app.skillsandagents.co
  bearer_methods_supported:
  - header
  evidence: https://app.skillsandagents.co/.well-known/oauth-protected-resource (HTTP 200, RFC 9728 metadata, fetched 2026-11-30); llms.txt says "A token is required."
  name: mcpBearer
  scopes:
  - mcp
  type: oauth2
slug: skillsandagents-co-authentication
source_filename: skillsandagents-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: https://app.skillsandagents.co/.well-known/oauth-protected-resource\ndocs: https://skillsandagents.co/llms.txt\nschemes:\n- name: none\n  type: none\n  applies_to: Catalog API (https://skillsandagents.co) -- the OpenAPI declares no securitySchemes and states \"No auth required.\"\n  evidence: https://skillsandagents.co/openapi.json\n- name: mcpBearer\n  type: oauth2\n  bearer_methods_supported: [header]\n  authorization_servers: [https://app.skillsandagents.co]\n  scopes: [mcp]\n  applies_to: Catalog MCP endpoint https://app.skillsandagents.co/catalog/mcp\n  evidence: https://app.skillsandagents.co/.well-known/oauth-protected-resource (HTTP 200, RFC 9728 metadata, fetched 2026-11-30); llms.txt says \"A token is required.\"\nnote: Authorization-server endpoints were not called (probe safety). Token issuance flow is not documented on any public page read.\n"
source_yaml_url: https://artifacts.apis.io/skillsandagents-co/authentication/skillsandagents-co-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agent Skills
- Claude
- Plugins
- MCP
- Catalog
---
