---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pewesenergy-com-catalogue-api-openapi.yml
  format: yaml
  label: PEWES ENERGY Catalogue API
  slug: pewesenergy-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pewesenergy-com/openapi/pewesenergy-com-catalogue-api-openapi.yml
- filename: pewesenergy-com-reseller-api-openapi.yml
  format: yaml
  label: PEWES ENERGY Reseller API
  slug: pewesenergy-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pewesenergy-com/openapi/pewesenergy-com-reseller-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PEWES ENERGY Authentication
name_suffix: Authentication
oauth_flows: []
overview: PEWES ENERGY secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PEWES ENERGY
provider_slug: pewesenergy-com
scheme_count: 1
schemes:
- description: A reseller key issued by PEWES ENERGY after the call booked at /become-a-reseller. No self-service registration.
  name: resellerKey
  scheme: bearer
  sources:
  - openapi/pewesenergy-com-openapi.yml
  type: http
slug: pewesenergy-com-authentication
source_filename: pewesenergy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pewesenergy-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: resellerKey\n  type: http\n  scheme: bearer\n  description: A reseller key issued by PEWES ENERGY after the call booked at /become-a-reseller.\n    No self-service registration.\n  sources:\n  - openapi/pewesenergy-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pewesenergy-com/authentication/pewesenergy-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Energy Drinks
- Consumer Brand
- E-Commerce
- Subscription
- Beverages
---
