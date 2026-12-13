---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: breachhunter-getingeniousai-com-health-api-openapi.yml
  format: yaml
  label: BreachHunter (Ingenious AI) Health API
  slug: breachhunter-getingeniousai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breachhunter-getingeniousai-com/openapi/breachhunter-getingeniousai-com-health-api-openapi.yml
- filename: breachhunter-getingeniousai-com-scans-api-openapi.yml
  format: yaml
  label: BreachHunter (Ingenious AI) Scans API
  slug: breachhunter-getingeniousai-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breachhunter-getingeniousai-com/openapi/breachhunter-getingeniousai-com-scans-api-openapi.yml
- filename: breachhunter-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: BreachHunter (Ingenious AI) Usage API
  slug: breachhunter-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breachhunter-getingeniousai-com/openapi/breachhunter-getingeniousai-com-usage-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: BreachHunter (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: BreachHunter (Ingenious AI) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BreachHunter (Ingenious AI)
provider_slug: breachhunter-getingeniousai-com
scheme_count: 1
schemes:
- description: API key sent in the X-API-Key header. Keys are issued in the platform dashboard; gated operations return 401 without a valid key.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/breachhunter-getingeniousai-com-openapi.json
  type: apiKey
slug: breachhunter-getingeniousai-com-authentication
source_filename: breachhunter-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/breachhunter-getingeniousai-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key sent in the X-API-Key header. Keys are issued in the platform dashboard;\n    gated operations return 401 without a valid key.\n  sources:\n  - openapi/breachhunter-getingeniousai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/breachhunter-getingeniousai-com/authentication/breachhunter-getingeniousai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Security
- Vulnerability Scanning
- Web
---
