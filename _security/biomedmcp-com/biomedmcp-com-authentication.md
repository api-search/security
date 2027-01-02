---
anonymous_access: false
api_key_in: []
api_specs:
- filename: biomedmcp-com-biomed-api-openapi.yml
  format: yaml
  label: Biomed MCP Biomed API
  slug: biomedmcp-com-biomed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biomedmcp-com/openapi/biomedmcp-com-biomed-api-openapi.yml
- filename: biomedmcp-com-feedback-api-openapi.yml
  format: yaml
  label: Biomed MCP Feedback API
  slug: biomedmcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biomedmcp-com/openapi/biomedmcp-com-feedback-api-openapi.yml
- filename: biomedmcp-com-papers-api-openapi.yml
  format: yaml
  label: Biomed MCP Papers API
  slug: biomedmcp-com-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biomedmcp-com/openapi/biomedmcp-com-papers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Biomed MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Biomed MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Biomed MCP
provider_slug: biomedmcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://biomedmcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/biomedmcp-com-openapi.json
  type: http
slug: biomedmcp-com-authentication
source_filename: biomedmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/biomedmcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://biomedmcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/biomedmcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/biomedmcp-com/authentication/biomedmcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Medical
- Data
- MCP
---
