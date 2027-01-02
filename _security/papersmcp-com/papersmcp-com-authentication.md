---
anonymous_access: false
api_key_in: []
api_specs:
- filename: papersmcp-com-biomed-api-openapi.yml
  format: yaml
  label: Papers MCP Biomed API
  slug: papersmcp-com-biomed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papersmcp-com/openapi/papersmcp-com-biomed-api-openapi.yml
- filename: papersmcp-com-feedback-api-openapi.yml
  format: yaml
  label: Papers MCP Feedback API
  slug: papersmcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papersmcp-com/openapi/papersmcp-com-feedback-api-openapi.yml
- filename: papersmcp-com-papers-api-openapi.yml
  format: yaml
  label: Papers MCP Papers API
  slug: papersmcp-com-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papersmcp-com/openapi/papersmcp-com-papers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Papers MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Papers MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Papers MCP
provider_slug: papersmcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://papersmcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/openapi.json
  - openapi/papersmcp-com-openapi.json
  type: http
slug: papersmcp-com-authentication
source_filename: papersmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/openapi.json, openapi/papersmcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://papersmcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/openapi.json\n  - openapi/papersmcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/papersmcp-com/authentication/papersmcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Research
- Academic
- Artificial Intelligence
- Data
---
