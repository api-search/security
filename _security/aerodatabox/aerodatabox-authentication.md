---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aerodatabox-aircraft-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Aircraft API
  slug: aerodatabox-aircraft-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-aircraft-api-api-openapi.yml
- filename: aerodatabox-airport-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Airport API
  slug: aerodatabox-airport-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-airport-api-api-openapi.yml
- filename: aerodatabox-flight-alert-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Flight Alert API
  slug: aerodatabox-flight-alert-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-flight-alert-api-api-openapi.yml
- filename: aerodatabox-flight-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Flight API
  slug: aerodatabox-flight-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-flight-api-api-openapi.yml
- filename: aerodatabox-healthcheck-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Healthcheck API
  slug: aerodatabox-healthcheck-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-healthcheck-api-api-openapi.yml
- filename: aerodatabox-industry-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Industry API
  slug: aerodatabox-industry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-industry-api-api-openapi.yml
- filename: aerodatabox-miscellaneous-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Miscellaneous API
  slug: aerodatabox-miscellaneous-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-miscellaneous-api-api-openapi.yml
- filename: aerodatabox-statistical-api-api-openapi.yml
  format: yaml
  label: AeroDataBox Statistical API
  slug: aerodatabox-statistical-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodatabox/openapi/aerodatabox-statistical-api-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AeroDataBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: AeroDataBox secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AeroDataBox
provider_slug: aerodatabox
scheme_count: 1
schemes:
- description: API key
  in: header
  name: X-Api-Key
  parameter: X-Api-Key
  sources:
  - openapi/aerodatabox-openapi.json
  type: apiKey
slug: aerodatabox-authentication
source_filename: aerodatabox-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/aerodatabox-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-Api-Key\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key\n  sources:\n  - openapi/aerodatabox-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/aerodatabox/authentication/aerodatabox-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Aviation
- Flights
- Aerospace
- Flight Data
- Airport Data
---
