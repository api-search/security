---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: superscribe-io-company-calls-api-openapi.yml
  format: yaml
  label: Superscribe Company calls API
  slug: superscribe-io-company-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-company-calls-api-openapi.yml
- filename: superscribe-io-recordings-api-openapi.yml
  format: yaml
  label: Superscribe Recordings API
  slug: superscribe-io-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-recordings-api-openapi.yml
- filename: superscribe-io-reports-api-openapi.yml
  format: yaml
  label: Superscribe Reports API
  slug: superscribe-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-reports-api-openapi.yml
- filename: superscribe-io-webhooks-api-openapi.yml
  format: yaml
  label: Superscribe Webhooks API
  slug: superscribe-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-webhooks-api-openapi.yml
- filename: superscribe-io-work-log-api-openapi.yml
  format: yaml
  label: Superscribe Work log API
  slug: superscribe-io-work-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-work-log-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Superscribe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Superscribe secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Superscribe
provider_slug: superscribe-io
scheme_count: 1
schemes:
- description: 'API key starting with `ss_`. Create one at https://superscribe.io/dashboard/api. Keys carry scopes, fixed when the key is made: `read` (recordings, search, reports and the work log; every key made on the API page has it), `worklog:write` (edit time reports: the Can edit time reports box) and `billing:read` (prices and the per-task total: the Can read billing box; no other scope includes it). A key'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/superscribe-io-openapi.yml
  type: apiKey
slug: superscribe-io-authentication
source_filename: superscribe-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/superscribe-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'API key starting with `ss_`. Create one at https://superscribe.io/dashboard/api.\n    Keys carry scopes, fixed when the key is made: `read` (recordings, search, reports and the\n    work log; every key made on the API page has it), `worklog:write` (edit time reports: the\n    Can edit time reports box) and `billing:read` (prices and the per-task total: the Can read\n    billing box; no other scope includes it). A key'\n  sources:\n  - openapi/superscribe-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/superscribe-io/authentication/superscribe-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Call Notes
- Productivity
- Mobile
---
