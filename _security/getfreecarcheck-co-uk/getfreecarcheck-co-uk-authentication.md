---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: getfreecarcheck-co-uk-defects-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Defects API
  slug: getfreecarcheck-co-uk-defects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-defects-api-openapi.yml
- filename: getfreecarcheck-co-uk-emissions-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Emissions API
  slug: getfreecarcheck-co-uk-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-emissions-api-openapi.yml
- filename: getfreecarcheck-co-uk-mileage-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Mileage API
  slug: getfreecarcheck-co-uk-mileage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-mileage-api-openapi.yml
- filename: getfreecarcheck-co-uk-models-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Models API
  slug: getfreecarcheck-co-uk-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-models-api-openapi.yml
- filename: getfreecarcheck-co-uk-national-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck National API
  slug: getfreecarcheck-co-uk-national-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-national-api-openapi.yml
- filename: getfreecarcheck-co-uk-rankings-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Rankings API
  slug: getfreecarcheck-co-uk-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-rankings-api-openapi.yml
- filename: getfreecarcheck-co-uk-recalls-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Recalls API
  slug: getfreecarcheck-co-uk-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-recalls-api-openapi.yml
- filename: getfreecarcheck-co-uk-reliability-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Reliability API
  slug: getfreecarcheck-co-uk-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-reliability-api-openapi.yml
- filename: getfreecarcheck-co-uk-tax-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Tax API
  slug: getfreecarcheck-co-uk-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-tax-api-openapi.yml
- filename: getfreecarcheck-co-uk-usage-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Usage API
  slug: getfreecarcheck-co-uk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-usage-api-openapi.yml
- filename: getfreecarcheck-co-uk-vehicles-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Vehicles API
  slug: getfreecarcheck-co-uk-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-vehicles-api-openapi.yml
- filename: getfreecarcheck-co-uk-zones-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Zones API
  slug: getfreecarcheck-co-uk-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-zones-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: GetFreeCarCheck Authentication
name_suffix: Authentication
oauth_flows: []
overview: GetFreeCarCheck secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GetFreeCarCheck
provider_slug: getfreecarcheck-co-uk
scheme_count: 1
schemes:
- description: 'Free by email: https://getfreecarcheck.co.uk/developers#key'
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/getfreecarcheck-co-uk-openapi.json
  type: apiKey
slug: getfreecarcheck-co-uk-authentication
source_filename: getfreecarcheck-co-uk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/getfreecarcheck-co-uk-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'Free by email: https://getfreecarcheck.co.uk/developers#key'\n  sources:\n  - openapi/getfreecarcheck-co-uk-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/getfreecarcheck-co-uk/authentication/getfreecarcheck-co-uk-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Vehicle History
- MOT Checks
- Emissions
- Vehicle Tax
- Safety Recalls
- Reliability Index
---
