---
anonymous_access: true
api_key_in: []
api_specs:
- filename: capabilities-work-setup-api-openapi.yml
  format: yaml
  label: capabilities.work Setup API
  slug: capabilities-work-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilities-work/openapi/capabilities-work-setup-api-openapi.yml
- filename: capabilities-work-solutions-api-openapi.yml
  format: yaml
  label: capabilities.work Solutions API
  slug: capabilities-work-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilities-work/openapi/capabilities-work-solutions-api-openapi.yml
- filename: capabilities-work-meta-api-openapi.yml
  format: yaml
  label: capabilities.work Meta API
  slug: capabilities-work-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilities-work/openapi/capabilities-work-meta-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: capabilities.work Authentication
name_suffix: Authentication
oauth_flows: []
overview: capabilities.work declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: capabilities.work
provider_slug: capabilities-work
scheme_count: 1
schemes:
- description: No API key, no account, no sign-up. Call the REST API, MCP server (https://capabilities.work/mcp) or A2A endpoint (https://capabilities.work/a2a) directly.
  evidence: 'api-onboarding: "authentication": {"methods": [{"id": "none", "type": "none"}]}; developers page: "No key, no account, no cost."'
  type: none
slug: capabilities-work-authentication
source_filename: capabilities-work-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: searched\nsource: https://capabilities.work/.well-known/api-onboarding\ndocs: https://capabilities.work/developers/\nschemes:\n- type: none\n  description: No API key, no account, no sign-up. Call the REST API, MCP server (https://capabilities.work/mcp) or A2A endpoint (https://capabilities.work/a2a) directly.\n  evidence: 'api-onboarding: \"authentication\": {\"methods\": [{\"id\": \"none\", \"type\": \"none\"}]}; developers page: \"No key, no account, no cost.\"'\nnote: The OpenAPI 3.1 contract declares no securitySchemes, consistent with the documented open access.\n"
source_yaml_url: https://artifacts.apis.io/capabilities-work/authentication/capabilities-work-authentication.yml
summary_line: 1 scheme
tags:
- Company
- API Discovery
- Search
- MCP
- A2A
- Agents
- API Catalog
---
