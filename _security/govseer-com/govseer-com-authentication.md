---
anonymous_access: false
api_key_in: []
api_specs:
- filename: govseer-com-labels-api-openapi.yml
  format: yaml
  label: Govseer Labels API
  slug: govseer-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-labels-api-openapi.yml
- filename: govseer-com-marketplaces-api-openapi.yml
  format: yaml
  label: Govseer Marketplaces API
  slug: govseer-com-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-marketplaces-api-openapi.yml
- filename: govseer-com-shipping-api-openapi.yml
  format: yaml
  label: Govseer Shipping API
  slug: govseer-com-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-shipping-api-openapi.yml
- filename: govseer-com-sds-api-openapi.yml
  format: yaml
  label: Govseer Safety Data Sheets API
  slug: govseer-com-sds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-sds-api-openapi.yml
- filename: govseer-com-cpsc-certificates-api-openapi.yml
  format: yaml
  label: Govseer CPSC Certificates API
  slug: govseer-com-cpsc-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-cpsc-certificates-api-openapi.yml
- filename: govseer-com-upcoming-rules-api-openapi.yml
  format: yaml
  label: Govseer Upcoming Rules API
  slug: govseer-com-upcoming-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govseer-com/openapi/govseer-com-upcoming-rules-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Govseer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Govseer secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Govseer
provider_slug: govseer-com
scheme_count: 1
schemes:
- bearerFormat: gsk_live_…
  description: Create a key under API keys on your govseer.com account page. It acts for your account and uses its monthly checks.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/govseer-com-cpsc-certificates-api-openapi.yml
  - openapi/govseer-com-sds-api-openapi.yml
  - openapi/govseer-com-shipping-api-openapi.yml
  - openapi/govseer-com-upcoming-rules-api-openapi.yml
  type: http
slug: govseer-com-authentication
source_filename: govseer-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/govseer-com-cpsc-certificates-api-openapi.yml, openapi/govseer-com-sds-api-openapi.yml,\n  openapi/govseer-com-shipping-api-openapi.yml, openapi/govseer-com-upcoming-rules-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: gsk_live_…\n  description: Create a key under API keys on your govseer.com account page. It acts for your\n    account and uses its monthly checks.\n  sources:\n  - openapi/govseer-com-cpsc-certificates-api-openapi.yml\n  - openapi/govseer-com-sds-api-openapi.yml\n  - openapi/govseer-com-shipping-api-openapi.yml\n  - openapi/govseer-com-upcoming-rules-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/govseer-com/authentication/govseer-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Compliance
- Packaging
- Hazard Labels
- Safety Data Sheets
- Shipping
- Product Safety
---
