---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryisomor-com-capabilities-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Capabilities API
  slug: tryisomor-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-capabilities-api-openapi.yml
- filename: tryisomor-com-files-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Files API
  slug: tryisomor-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-files-api-openapi.yml
- filename: tryisomor-com-quota-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Quota API
  slug: tryisomor-com-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-quota-api-openapi.yml
- filename: tryisomor-com-translations-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Translations API
  slug: tryisomor-com-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-translations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Edmunds Studio Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: Edmunds Studio Limited secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Edmunds Studio Limited
provider_slug: tryisomor-com
scheme_count: 1
schemes:
- description: API key supplied after approval, not a website session or MCP OAuth token. Use only with the configured API origin.
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/tryisomor-com-openapi.json
  type: http
slug: tryisomor-com-authentication
source_filename: tryisomor-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tryisomor-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: API key supplied after approval, not a website session or MCP OAuth token. Use\n    only with the configured API origin.\n  sources:\n  - openapi/tryisomor-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tryisomor-com/authentication/tryisomor-com-authentication.yml
summary_line: http · 1 scheme
tags:
- PDF Translation
- Layout preservation
- Document Translation
- Bilingual PDFs
- Research Tools
- Technical manuals
---
