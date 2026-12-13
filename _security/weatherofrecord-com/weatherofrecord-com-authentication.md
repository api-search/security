---
anonymous_access: false
api_key_in: []
api_specs:
- filename: weatherofrecord-com-forecast-api-openapi.yml
  format: yaml
  label: Weather of Record Forecast API
  slug: weatherofrecord-com-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-forecast-api-openapi.yml
- filename: weatherofrecord-com-keys-api-openapi.yml
  format: yaml
  label: Weather of Record Keys API
  slug: weatherofrecord-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-keys-api-openapi.yml
- filename: weatherofrecord-com-lookups-api-openapi.yml
  format: yaml
  label: Weather of Record Lookups API
  slug: weatherofrecord-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-lookups-api-openapi.yml
- filename: weatherofrecord-com-openapi-json-api-openapi.yml
  format: yaml
  label: Weather of Record Openapi.json API
  slug: weatherofrecord-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-openapi-json-api-openapi.yml
- filename: weatherofrecord-com-storms-api-openapi.yml
  format: yaml
  label: Weather of Record Storms API
  slug: weatherofrecord-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-storms-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Weather of Record Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weather of Record secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Weather of Record
provider_slug: weatherofrecord-com
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/weatherofrecord-com-openapi.json
  type: http
slug: weatherofrecord-com-authentication
source_filename: weatherofrecord-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/weatherofrecord-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/weatherofrecord-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/weatherofrecord-com/authentication/weatherofrecord-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Weather
- Records
- Data
- Insurance
---
