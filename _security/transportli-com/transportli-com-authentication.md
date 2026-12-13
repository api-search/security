---
anonymous_access: false
api_key_in: []
api_specs:
- filename: transportli-com-estimates-api-openapi.yml
  format: yaml
  label: Transportli Estimates API
  slug: transportli-com-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportli-com/openapi/transportli-com-estimates-api-openapi.yml
- filename: transportli-com-requests-api-openapi.yml
  format: yaml
  label: Transportli Requests API
  slug: transportli-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportli-com/openapi/transportli-com-requests-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Transportli Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transportli secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Transportli
provider_slug: transportli-com
scheme_count: 1
schemes:
- description: 'API key: tl_live_... for real requests, tl_test_... for the sandbox (no carrier is contacted, sample bids are created).'
  name: bearer
  scheme: bearer
  sources:
  - openapi/transportli-com-openapi.yml
  type: http
slug: transportli-com-authentication
source_filename: transportli-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/transportli-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'API key: tl_live_... for real requests, tl_test_... for the sandbox (no carrier\n    is contacted, sample bids are created).'\n  sources:\n  - openapi/transportli-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/transportli-com/authentication/transportli-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Freight
- Automotive
- Shipping
- LTL
---
