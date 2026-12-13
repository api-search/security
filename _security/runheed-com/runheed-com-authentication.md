---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: runheed-com-ingest-api-openapi.yml
  format: yaml
  label: Runheed Ingest API
  slug: runheed-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runheed-com/openapi/runheed-com-ingest-api-openapi.yml
- filename: runheed-com-mcp-api-openapi.yml
  format: yaml
  label: Runheed MCP API
  slug: runheed-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runheed-com/openapi/runheed-com-mcp-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Runheed Authentication
name_suffix: Authentication
oauth_flows: []
overview: Runheed secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Runheed
provider_slug: runheed-com
scheme_count: 2
schemes:
- description: 'The pk_... part of a project DSN. Authorization: Bearer pk_... also works.'
  in: header
  name: projectKey
  parameter: X-Runheed-Key
  sources:
  - openapi/runheed-com-openapi.json
  type: apiKey
- description: Agent key (al_...) from Settings > Agent keys.
  name: agentKey
  scheme: bearer
  sources:
  - openapi/runheed-com-openapi.json
  type: http
slug: runheed-com-authentication
source_filename: runheed-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/runheed-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: projectKey\n  type: apiKey\n  in: header\n  parameter: X-Runheed-Key\n  description: 'The pk_... part of a project DSN. Authorization: Bearer pk_... also works.'\n  sources:\n  - openapi/runheed-com-openapi.json\n- name: agentKey\n  type: http\n  scheme: bearer\n  description: Agent key (al_...) from Settings > Agent keys.\n  sources:\n  - openapi/runheed-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/runheed-com/authentication/runheed-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Error Tracking
- AI Integration
- SDK
- Pricing
---
