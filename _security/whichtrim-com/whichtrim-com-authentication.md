---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: whichtrim-com-advisories-api-openapi.yml
  format: yaml
  label: WhichTrim Advisories API
  slug: whichtrim-com-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-advisories-api-openapi.yml
- filename: whichtrim-com-bulletins-api-openapi.yml
  format: yaml
  label: WhichTrim Bulletins API
  slug: whichtrim-com-bulletins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-bulletins-api-openapi.yml
- filename: whichtrim-com-compare-api-openapi.yml
  format: yaml
  label: WhichTrim Compare API
  slug: whichtrim-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-compare-api-openapi.yml
- filename: whichtrim-com-grades-api-openapi.yml
  format: yaml
  label: WhichTrim Grades API
  slug: whichtrim-com-grades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-grades-api-openapi.yml
- filename: whichtrim-com-meta-api-openapi.yml
  format: yaml
  label: WhichTrim Meta API
  slug: whichtrim-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-meta-api-openapi.yml
- filename: whichtrim-com-recalls-api-openapi.yml
  format: yaml
  label: WhichTrim Recalls API
  slug: whichtrim-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-recalls-api-openapi.yml
- filename: whichtrim-com-trouble-codes-api-openapi.yml
  format: yaml
  label: WhichTrim Trouble codes API
  slug: whichtrim-com-trouble-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-trouble-codes-api-openapi.yml
- filename: whichtrim-com-vehicles-api-openapi.yml
  format: yaml
  label: WhichTrim Vehicles API
  slug: whichtrim-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-vehicles-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WhichTrim Authentication
name_suffix: Authentication
oauth_flows: []
overview: WhichTrim secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WhichTrim
provider_slug: whichtrim-com
scheme_count: 1
schemes:
- description: Create keys at https://whichtrim.com/dashboard/. RapidAPI users send X-RapidAPI-Key instead.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/whichtrim-com-openapi.yaml
  type: apiKey
slug: whichtrim-com-authentication
source_filename: whichtrim-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/whichtrim-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Create keys at https://whichtrim.com/dashboard/. RapidAPI users send X-RapidAPI-Key\n    instead.\n  sources:\n  - openapi/whichtrim-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/whichtrim-com/authentication/whichtrim-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Automotive
- Data
- VIN
- Recalls
---
