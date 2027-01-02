---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: qumulusai-jobs-api-openapi.yml
  format: yaml
  label: Qumulusai Jobs API
  slug: qumulusai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qumulusai/openapi/qumulusai-jobs-api-openapi.yml
- filename: qumulusai-servers-api-openapi.yml
  format: yaml
  label: Qumulusai Servers API
  slug: qumulusai-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qumulusai/openapi/qumulusai-servers-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Qumulusai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qumulusai secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Qumulusai
provider_slug: qumulusai
scheme_count: 1
schemes:
- description: 'Customer API key created in the QumulusAI portal (format qmls_live_...). Send it in the X-API-Key header; Authorization: Bearer with the same value is also accepted.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/qumulusai-openapi.json
  type: apiKey
slug: qumulusai-authentication
source_filename: qumulusai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/qumulusai-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Customer API key created in the QumulusAI portal (format qmls_live_...). Send\n    it in the X-API-Key header; Authorization: Bearer with the same value is also accepted.'\n  sources:\n  - openapi/qumulusai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/qumulusai/authentication/qumulusai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Cloud
- GPU
- Infrastructure
---
