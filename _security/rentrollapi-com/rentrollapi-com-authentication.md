---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rentrollapi-com-account-api-openapi.yml
  format: yaml
  label: RentRollAPI Account API
  slug: rentrollapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentrollapi-com/openapi/rentrollapi-com-account-api-openapi.yml
- filename: rentrollapi-com-extraction-api-openapi.yml
  format: yaml
  label: RentRollAPI Extraction API
  slug: rentrollapi-com-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentrollapi-com/openapi/rentrollapi-com-extraction-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RentRollAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: RentRollAPI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RentRollAPI
provider_slug: rentrollapi-com
scheme_count: 1
schemes:
- description: 'API key issued at rentrollapi.com (format: rr_live_...).'
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/rentrollapi-com-openapi.json
  type: apiKey
slug: rentrollapi-com-authentication
source_filename: rentrollapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rentrollapi-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'API key issued at rentrollapi.com (format: rr_live_...).'\n  sources:\n  - openapi/rentrollapi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rentrollapi-com/authentication/rentrollapi-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Fintech
- Real Estate
- Data Extraction
- Automation
---
