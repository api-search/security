---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: iban-analyzer-com-free-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Free API
  slug: iban-analyzer-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-free-api-openapi.yml
- filename: iban-analyzer-com-lookup-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Lookup API
  slug: iban-analyzer-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-lookup-api-openapi.yml
- filename: iban-analyzer-com-reference-api-openapi.yml
  format: yaml
  label: IBAN Analyzer Reference API
  slug: iban-analyzer-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iban-analyzer-com/openapi/iban-analyzer-com-reference-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: IBAN Analyzer Authentication
name_suffix: Authentication
oauth_flows: []
overview: IBAN Analyzer secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: IBAN Analyzer
provider_slug: iban-analyzer-com
scheme_count: 1
schemes:
- description: Created with your account and shown on the dashboard.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/iban-analyzer-com-openapi.json
  type: apiKey
slug: iban-analyzer-com-authentication
source_filename: iban-analyzer-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/iban-analyzer-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Created with your account and shown on the dashboard.\n  sources:\n  - openapi/iban-analyzer-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/iban-analyzer-com/authentication/iban-analyzer-com-authentication.yml
summary_line: apiKey · header ApiKeyAuth · 1 scheme
tags:
- Finance
- Banking
- Validation
- API
- Open-Source
---
