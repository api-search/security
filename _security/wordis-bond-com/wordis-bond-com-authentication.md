---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wordis-bond-com-api-keys-api-openapi.yml
  format: yaml
  label: Word Is Bond API keys API
  slug: wordis-bond-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-api-keys-api-openapi.yml
- filename: wordis-bond-com-billing-api-openapi.yml
  format: yaml
  label: Word Is Bond Billing API
  slug: wordis-bond-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-billing-api-openapi.yml
- filename: wordis-bond-com-flows-api-openapi.yml
  format: yaml
  label: Word Is Bond Flows API
  slug: wordis-bond-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-flows-api-openapi.yml
- filename: wordis-bond-com-meta-api-openapi.yml
  format: yaml
  label: Word Is Bond Meta API
  slug: wordis-bond-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-meta-api-openapi.yml
- filename: wordis-bond-com-monitoring-api-openapi.yml
  format: yaml
  label: Word Is Bond Monitoring API
  slug: wordis-bond-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-monitoring-api-openapi.yml
- filename: wordis-bond-com-numbers-api-openapi.yml
  format: yaml
  label: Word Is Bond Numbers API
  slug: wordis-bond-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-numbers-api-openapi.yml
- filename: wordis-bond-com-outcome-api-openapi.yml
  format: yaml
  label: Word Is Bond Outcome API
  slug: wordis-bond-com-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-outcome-api-openapi.yml
- filename: wordis-bond-com-recording-api-openapi.yml
  format: yaml
  label: Word Is Bond Recording API
  slug: wordis-bond-com-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-recording-api-openapi.yml
- filename: wordis-bond-com-reports-api-openapi.yml
  format: yaml
  label: Word Is Bond Reports API
  slug: wordis-bond-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-reports-api-openapi.yml
- filename: wordis-bond-com-suites-api-openapi.yml
  format: yaml
  label: Word Is Bond Suites API
  slug: wordis-bond-com-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-suites-api-openapi.yml
- filename: wordis-bond-com-testing-api-openapi.yml
  format: yaml
  label: Word Is Bond Testing API
  slug: wordis-bond-com-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-testing-api-openapi.yml
- filename: wordis-bond-com-trends-api-openapi.yml
  format: yaml
  label: Word Is Bond Trends API
  slug: wordis-bond-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-trends-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Word Is Bond Authentication
name_suffix: Authentication
oauth_flows: []
overview: Word Is Bond secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Word Is Bond
provider_slug: wordis-bond-com
scheme_count: 1
schemes:
- bearerFormat: wb_live_*
  description: 'Send your API key as a bearer token on every request: `Authorization: Bearer wb_live_…`. Create one at POST /api/api-keys (the raw token is shown once). Only a SHA-256 hash is stored.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/wordis-bond-com-openapi.json
  type: http
slug: wordis-bond-com-authentication
source_filename: wordis-bond-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/wordis-bond-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: wb_live_*\n  description: 'Send your API key as a bearer token on every request: `Authorization: Bearer\n    wb_live_…`. Create one at POST /api/api-keys (the raw token is shown once). Only a SHA-256\n    hash is stored.'\n  sources:\n  - openapi/wordis-bond-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wordis-bond-com/authentication/wordis-bond-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Voice
- Testing
- QA
- Contact Center
- IVR
---
