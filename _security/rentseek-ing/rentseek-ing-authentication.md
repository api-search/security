---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rentseek-ing-evidence-api-openapi.yml
  format: yaml
  label: RentSeek.ing Evidence API
  slug: rentseek-ing-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-evidence-api-openapi.yml
- filename: rentseek-ing-executive-compensation-api-openapi.yml
  format: yaml
  label: RentSeek.ing Executive Compensation API
  slug: rentseek-ing-executive-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-executive-compensation-api-openapi.yml
- filename: rentseek-ing-feedback-api-openapi.yml
  format: yaml
  label: RentSeek.ing Feedback API
  slug: rentseek-ing-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-feedback-api-openapi.yml
- filename: rentseek-ing-material-changes-api-openapi.yml
  format: yaml
  label: RentSeek.ing Material Changes API
  slug: rentseek-ing-material-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentseek-ing/openapi/rentseek-ing-material-changes-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: RentSeek.ing Authentication
name_suffix: Authentication
oauth_flows: []
overview: RentSeek.ing secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RentSeek.ing
provider_slug: rentseek-ing
scheme_count: 2
schemes:
- description: 'API key for authentication. Equivalent to Authorization: Bearer on REST. A user''s first API key or OAuth grant adds 100 lifetime credits.'
  in: header
  name: X-API-KEY
  parameter: X-API-KEY
  sources:
  - openapi/rentseek-ing-openapi.yml
  type: apiKey
- description: 'Same rsk_live_ or rsk_test_ key as X-API-KEY. Agents may send Authorization: Bearer <key>. OAuth access tokens are MCP-only.'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/rentseek-ing-openapi.yml
  type: http
slug: rentseek-ing-authentication
source_filename: rentseek-ing-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rentseek-ing-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: X-API-KEY\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: 'API key for authentication. Equivalent to Authorization: Bearer on REST. A user''s\n    first API key or OAuth grant adds 100 lifetime credits.'\n  sources:\n  - openapi/rentseek-ing-openapi.yml\n- name: Bearer\n  type: http\n  scheme: bearer\n  description: 'Same rsk_live_ or rsk_test_ key as X-API-KEY. Agents may send Authorization:\n    Bearer <key>. OAuth access tokens are MCP-only.'\n  sources:\n  - openapi/rentseek-ing-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rentseek-ing/authentication/rentseek-ing-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Executive Compensation
- SEC Filings
- Research
- Rankings
- Data
---
