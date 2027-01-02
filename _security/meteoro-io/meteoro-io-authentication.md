---
anonymous_access: true
api_key_in: []
api_specs:
- filename: meteoro-io-meteoro-api-openapi.yml
  format: yaml
  label: Meteoro Minerals Meteoro API
  slug: meteoro-io-meteoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteoro-io/openapi/meteoro-io-meteoro-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Meteoro Minerals Authentication
name_suffix: Authentication
oauth_flows: []
overview: Meteoro Minerals declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Meteoro Minerals
provider_slug: meteoro-io
scheme_count: 1
schemes:
- applies_to:
  - REST API
  - MCP server
  evidence: MCP server https://mcp.meteoro.io/mcp Copy Streamable HTTP · no login · read only · 60 calls per minute per IP
  name: anonymous
  type: none
slug: meteoro-io-authentication
source_filename: meteoro-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.meteoro.io/en/agents\n- https://www.meteoro.io/.well-known/mcp.json\ndocs: https://www.meteoro.io/en/agents\nsummary: 'Both public surfaces are anonymous: the docs state \"no login\" for the MCP server and the REST API, the OpenAPI declares no securitySchemes, and mcp.json declares authentication none.'\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - REST API\n  - MCP server\n  evidence: MCP server https://mcp.meteoro.io/mcp Copy Streamable HTTP · no login · read only · 60 calls per minute per IP\n"
source_yaml_url: https://artifacts.apis.io/meteoro-io/authentication/meteoro-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Mining
- Construction Materials
- Aggregates
- Colombia
- MCP
- Agents
- Read Only
---
