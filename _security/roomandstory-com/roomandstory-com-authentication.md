---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roomandstory-com-agents-api-openapi.yml
  format: yaml
  label: Room & Story Agents API
  slug: roomandstory-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomandstory-com/openapi/roomandstory-com-agents-api-openapi.yml
- filename: roomandstory-com-mcp-api-openapi.yml
  format: yaml
  label: Room & Story MCP API
  slug: roomandstory-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomandstory-com/openapi/roomandstory-com-mcp-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Room & Story Authentication
name_suffix: Authentication
oauth_flows: []
overview: Room & Story secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Room & Story
provider_slug: roomandstory-com
scheme_count: 1
schemes:
- bearerFormat: Room & Story agent key
  description: Create a key at https://roomandstory.com/agents/connect. Each key has an account scope, render allowance and expiry.
  name: AgentKey
  scheme: bearer
  sources:
  - openapi/roomandstory-com-openapi.yml
  type: http
slug: roomandstory-com-authentication
source_filename: roomandstory-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/roomandstory-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: AgentKey\n  type: http\n  scheme: bearer\n  bearerFormat: Room & Story agent key\n  description: Create a key at https://roomandstory.com/agents/connect. Each key has an account\n    scope, render allowance and expiry.\n  sources:\n  - openapi/roomandstory-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/roomandstory-com/authentication/roomandstory-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Virtual Staging
- Real Estate
- Interior Design
- Software-as-a-Service
---
