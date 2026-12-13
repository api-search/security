---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rowattest-com-attestations-api-openapi.yml
  format: yaml
  label: RowAttest Attestations API
  slug: rowattest-com-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-attestations-api-openapi.yml
- filename: rowattest-com-projects-api-openapi.yml
  format: yaml
  label: RowAttest Projects API
  slug: rowattest-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-projects-api-openapi.yml
- filename: rowattest-com-runs-api-openapi.yml
  format: yaml
  label: RowAttest Runs API
  slug: rowattest-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-runs-api-openapi.yml
- filename: rowattest-com-verify-api-openapi.yml
  format: yaml
  label: RowAttest Verify API
  slug: rowattest-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-verify-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RowAttest Authentication
name_suffix: Authentication
oauth_flows: []
overview: RowAttest secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RowAttest
provider_slug: rowattest-com
scheme_count: 1
schemes:
- description: 'A RowAttest API key: "Authorization: Bearer rak_…".'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/rowattest-com-openapi.json
  type: http
slug: rowattest-com-authentication
source_filename: rowattest-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rowattest-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'A RowAttest API key: \"Authorization: Bearer rak_…\".'\n  sources:\n  - openapi/rowattest-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rowattest-com/authentication/rowattest-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Security
- Supabase
- RLS
- Data Protection
- Software-as-a-Service
---
