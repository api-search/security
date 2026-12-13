---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: runriva-com-account-api-openapi.yml
  format: yaml
  label: RunRiva Account API
  slug: runriva-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-account-api-openapi.yml
- filename: runriva-com-discovery-api-openapi.yml
  format: yaml
  label: RunRiva Discovery API
  slug: runriva-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-discovery-api-openapi.yml
- filename: runriva-com-questions-api-openapi.yml
  format: yaml
  label: RunRiva Questions API
  slug: runriva-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-questions-api-openapi.yml
- filename: runriva-com-reports-api-openapi.yml
  format: yaml
  label: RunRiva Reports API
  slug: runriva-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-reports-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: RunRiva Authentication
name_suffix: Authentication
oauth_flows: []
overview: RunRiva secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RunRiva
provider_slug: runriva-com
scheme_count: 2
schemes:
- description: 'API key (`qb_pk_*` publishable / `qb_sk_*` secret). Also accepted via `Authorization: Bearer <key>`.'
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/runriva-com-openapi.json
  type: apiKey
- description: Same key as `ApiKey`, passed via Authorization header.
  name: BearerKey
  scheme: bearer
  sources:
  - openapi/runriva-com-openapi.json
  type: http
slug: runriva-com-authentication
source_filename: runriva-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/runriva-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key (`qb_pk_*` publishable / `qb_sk_*` secret). Also accepted via `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/runriva-com-openapi.json\n- name: BearerKey\n  type: http\n  scheme: bearer\n  description: Same key as `ApiKey`, passed via Authorization header.\n  sources:\n  - openapi/runriva-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/runriva-com/authentication/runriva-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Quiz
- Trivia
- Education
- Entertainment
---
