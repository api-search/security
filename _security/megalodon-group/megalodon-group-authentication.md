---
anonymous_access: false
api_key_in: []
api_specs:
- filename: megalodon-group-company-pairs-sample-json-api-openapi.yml
  format: yaml
  label: Pairdock Company Pairs.sample.json API
  slug: megalodon-group-company-pairs-sample-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-company-pairs-sample-json-api-openapi.yml
- filename: megalodon-group-crm-api-openapi.yml
  format: yaml
  label: Pairdock CRM API
  slug: megalodon-group-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-crm-api-openapi.yml
- filename: megalodon-group-markdown-api-openapi.yml
  format: yaml
  label: Pairdock Markdown API
  slug: megalodon-group-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-markdown-api-openapi.yml
- filename: megalodon-group-memory-api-openapi.yml
  format: yaml
  label: Pairdock Memory API
  slug: megalodon-group-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-memory-api-openapi.yml
- filename: megalodon-group-transcription-api-openapi.yml
  format: yaml
  label: Pairdock Transcription API
  slug: megalodon-group-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-transcription-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pairdock Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pairdock secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pairdock
provider_slug: megalodon-group
scheme_count: 1
schemes:
- description: Generate your own private 32 random bytes encoded as 64 lowercase hex characters. Reuse for one namespace.
  name: memoryToken
  scheme: bearer
  sources:
  - openapi/megalodon-group-openapi.yml
  type: http
slug: megalodon-group-authentication
source_filename: megalodon-group-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/megalodon-group-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: memoryToken\n  type: http\n  scheme: bearer\n  description: Generate your own private 32 random bytes encoded as 64 lowercase hex characters.\n    Reuse for one namespace.\n  sources:\n  - openapi/megalodon-group-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/megalodon-group/authentication/megalodon-group-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- CRM
- Deduplication
- Entity Resolution
- Web Scraping
- Agent Memory
- Transcription
- MCP
- A2A
- x402
- Agent-Native
---
