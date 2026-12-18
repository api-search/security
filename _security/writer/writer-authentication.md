---
anonymous_access: false
api_key_in: []
api_specs:
- filename: writer-file-api-api-openapi.yml
  format: yaml
  label: Writer File API
  slug: writer-file-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-file-api-api-openapi.yml
- filename: writer-generation-api-api-openapi.yml
  format: yaml
  label: Writer Generation API
  slug: writer-generation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-generation-api-api-openapi.yml
- filename: writer-kg-api-api-openapi.yml
  format: yaml
  label: Writer KG API
  slug: writer-kg-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-kg-api-api-openapi.yml
- filename: writer-template-api-openapi.yml
  format: yaml
  label: Writer Template API
  slug: writer-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-template-api-openapi.yml
- filename: writer-tools-api-api-openapi.yml
  format: yaml
  label: Writer Tools API
  slug: writer-tools-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-tools-api-api-openapi.yml
- filename: writer-translation-api-openapi.yml
  format: yaml
  label: Writer Translation API
  slug: writer-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-translation-api-openapi.yml
- filename: writer-vision-api-openapi.yml
  format: yaml
  label: Writer Vision API
  slug: writer-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-vision-api-openapi.yml
- filename: writer-consumption-api-api-openapi.yml
  format: yaml
  label: Writer Consumption API
  slug: writer-consumption-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-consumption-api-api-openapi.yml
- filename: writer-logs-export-api-api-openapi.yml
  format: yaml
  label: Writer Logs Export API
  slug: writer-logs-export-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-logs-export-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Writer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Writer secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Writer
provider_slug: writer
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Bearer authentication header of the form `Bearer <token>`, where `<token>` is your [Writer API key](https://dev.writer.com/api-reference/api-keys).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/writer-admin-api-openapi.yml
  - openapi/writer-file-api-api-openapi.yml
  - openapi/writer-generation-api-api-openapi.yml
  - openapi/writer-kg-api-api-openapi.yml
  - openapi/writer-template-api-openapi.yml
  - openapi/writer-tools-api-api-openapi.yml
  - openapi/writer-translation-api-openapi.yml
  - openapi/writer-vision-api-openapi.yml
  type: http
slug: writer-authentication
source_filename: writer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/writer-admin-api-openapi.yml, openapi/writer-file-api-api-openapi.yml, openapi/writer-generation-api-api-openapi.yml,\n  openapi/writer-kg-api-api-openapi.yml, openapi/writer-template-api-openapi.yml, openapi/writer-tools-api-api-openapi.yml,\n  openapi/writer-translation-api-openapi.yml, openapi/writer-vision-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Bearer authentication header of the form `Bearer <token>`, where `<token>` is\n    your [Writer API key](https://dev.writer.com/api-reference/api-keys).\n  sources:\n  - openapi/writer-admin-api-openapi.yml\n  - openapi/writer-file-api-api-openapi.yml\n  - openapi/writer-generation-api-api-openapi.yml\n  - openapi/writer-kg-api-api-openapi.yml\n  - openapi/writer-template-api-openapi.yml\n  - openapi/writer-tools-api-api-openapi.yml\n  - openapi/writer-translation-api-openapi.yml\n\
  \  - openapi/writer-vision-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/writer/authentication/writer-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- LLM
- Enterprise
- Content Generation
- Palmyra
- Agents
- Foundation Models
---
