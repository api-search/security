---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thatseoagent-com-discovery-api-openapi.yml
  format: yaml
  label: That SEO Agent Discovery API
  slug: thatseoagent-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatseoagent-com/openapi/thatseoagent-com-discovery-api-openapi.yml
- filename: thatseoagent-com-mcp-api-openapi.yml
  format: yaml
  label: That SEO Agent MCP API
  slug: thatseoagent-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatseoagent-com/openapi/thatseoagent-com-mcp-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: That SEO Agent Authentication
name_suffix: Authentication
oauth_flows: []
overview: That SEO Agent secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: That SEO Agent
provider_slug: thatseoagent-com
scheme_count: 1
schemes:
- description: 'An API key issued from the dashboard: `Authorization: Bearer sea_…`. Create one at https://thatseoagent.com/dashboard#api-keys.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/thatseoagent-com-openapi.json
  type: http
slug: thatseoagent-com-authentication
source_filename: thatseoagent-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/thatseoagent-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An API key issued from the dashboard: `Authorization: Bearer sea_…`. Create\n    one at https://thatseoagent.com/dashboard#api-keys.'\n  sources:\n  - openapi/thatseoagent-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thatseoagent-com/authentication/thatseoagent-com-authentication.yml
summary_line: http · 1 scheme
tags:
- SEO Tools
- Open Source
- MCP Server
- PageSpeed Insights
---
