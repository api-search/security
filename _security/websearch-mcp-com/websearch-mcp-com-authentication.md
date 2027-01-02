---
anonymous_access: false
api_key_in: []
api_specs:
- filename: websearch-mcp-com-feedback-api-openapi.yml
  format: yaml
  label: Web Search MCP Feedback API
  slug: websearch-mcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websearch-mcp-com/openapi/websearch-mcp-com-feedback-api-openapi.yml
- filename: websearch-mcp-com-web-api-openapi.yml
  format: yaml
  label: Web Search MCP Web API
  slug: websearch-mcp-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websearch-mcp-com/openapi/websearch-mcp-com-web-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Web Search MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Web Search MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Web Search MCP
provider_slug: websearch-mcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://websearch-mcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/websearch-mcp-com-openapi.json
  type: http
slug: websearch-mcp-com-authentication
source_filename: websearch-mcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/websearch-mcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://websearch-mcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/websearch-mcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/websearch-mcp-com/authentication/websearch-mcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Web Search
- AI Tools
- Search Results
---
