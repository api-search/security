---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: openuv-account-api-openapi.yml
  format: yaml
  label: OpenUV Account API
  slug: openuv-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openuv/openapi/openuv-account-api-openapi.yml
- filename: openuv-protection-api-openapi.yml
  format: yaml
  label: OpenUV Protection API
  slug: openuv-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openuv/openapi/openuv-protection-api-openapi.yml
- filename: openuv-uv-index-api-openapi.yml
  format: yaml
  label: OpenUV UV Index API
  slug: openuv-uv-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openuv/openapi/openuv-uv-index-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenUV Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenUV secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: OpenUV
provider_slug: openuv
scheme_count: 1
schemes:
- description: OpenUV API key issued from https://www.openuv.io/console
  evidence: 'curl -X GET ''https://api.openuv.io/api/v1/uv?lat=-33.34&lng=115.342'' -H ''x-access-token: Your_API_Key'' (homepage example)'
  in: header
  name: ApiKeyAuth
  parameter: x-access-token
  sources:
  - openapi/openuv-uv-index-api-openapi.yml
  - https://www.openuv.io/
  type: apiKey
slug: openuv-authentication
source_filename: openuv-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.openuv.io/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  oauth: false\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-access-token\n  description: OpenUV API key issued from https://www.openuv.io/console\n  sources:\n  - openapi/openuv-uv-index-api-openapi.yml\n  - https://www.openuv.io/\n  evidence: 'curl -X GET ''https://api.openuv.io/api/v1/uv?lat=-33.34&lng=115.342''\n    -H ''x-access-token: Your_API_Key'' (homepage example)'\ndocs: https://www.openuv.io/\n"
source_yaml_url: https://artifacts.apis.io/openuv/authentication/openuv-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Weather
- UV Index
- Sun
- Solar
- Geolocation
- Forecast
- Public APIs
---
