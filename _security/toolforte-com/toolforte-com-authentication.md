---
anonymous_access: false
api_key_in: []
api_specs:
- filename: toolforte-com-ai-api-openapi.yml
  format: yaml
  label: ToolForte AI API
  slug: toolforte-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolforte-com/openapi/toolforte-com-ai-api-openapi.yml
- filename: toolforte-com-keys-api-openapi.yml
  format: yaml
  label: ToolForte Keys API
  slug: toolforte-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolforte-com/openapi/toolforte-com-keys-api-openapi.yml
- filename: toolforte-com-memory-api-openapi.yml
  format: yaml
  label: ToolForte Memory API
  slug: toolforte-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolforte-com/openapi/toolforte-com-memory-api-openapi.yml
- filename: toolforte-com-render-api-openapi.yml
  format: yaml
  label: ToolForte Render API
  slug: toolforte-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolforte-com/openapi/toolforte-com-render-api-openapi.yml
- filename: toolforte-com-tools-api-openapi.yml
  format: yaml
  label: ToolForte Tools API
  slug: toolforte-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolforte-com/openapi/toolforte-com-tools-api-openapi.yml
- filename: toolforte-com-workflows-api-openapi.yml
  format: yaml
  label: ToolForte Workflows API
  slug: toolforte-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolforte-com/openapi/toolforte-com-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ToolForte Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToolForte secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ToolForte
provider_slug: toolforte-com
scheme_count: 1
schemes:
- description: 'API key (tf_...). Create one with POST /api/v1/keys/bootstrap or at https://toolforte.com/developers. It carries a monthly balance of credits shared by the REST API, the MCP server and the AI tools: 1 credit per call, 10 per AI generation, 25 per render. ToolForte Pro raises the monthly balance, and extra credits can be bought at any time without a subscription.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/toolforte-com-openapi.json
  type: http
slug: toolforte-com-authentication
source_filename: toolforte-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/toolforte-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key (tf_...). Create one with POST /api/v1/keys/bootstrap or at https://toolforte.com/developers.\n    It carries a monthly balance of credits shared by the REST API, the MCP server and the AI\n    tools: 1 credit per call, 10 per AI generation, 25 per render. ToolForte Pro raises the\n    monthly balance, and extra credits can be bought at any time without a subscription.'\n  sources:\n  - openapi/toolforte-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/toolforte-com/authentication/toolforte-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Browser Tools
- PDF
- Image Processing
- Artificial Intelligence
---
