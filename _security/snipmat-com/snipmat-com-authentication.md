---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: snipmat-com-account-api-openapi.yml
  format: yaml
  label: snipmat Account API
  slug: snipmat-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipmat-com/openapi/snipmat-com-account-api-openapi.yml
- filename: snipmat-com-removebg-api-openapi.yml
  format: yaml
  label: snipmat Removebg API
  slug: snipmat-com-removebg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipmat-com/openapi/snipmat-com-removebg-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: snipmat Authentication
name_suffix: Authentication
oauth_flows: []
overview: snipmat secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: snipmat
provider_slug: snipmat-com
scheme_count: 1
schemes:
- description: API key from snipmat.com/settings/api-keys (sm_live_...)
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/snipmat-com-openapi.yml
  type: apiKey
slug: snipmat-com-authentication
source_filename: snipmat-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/snipmat-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key from snipmat.com/settings/api-keys (sm_live_...)\n  sources:\n  - openapi/snipmat-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/snipmat-com/authentication/snipmat-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Background Removal
- Image Processing
---
