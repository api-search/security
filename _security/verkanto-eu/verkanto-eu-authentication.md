---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verkanto-eu-openapi.yml
  format: yaml
  label: Verkanto API
  slug: verkanto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verkanto-eu/openapi/verkanto-eu-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Verkanto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verkanto secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Verkanto
provider_slug: verkanto-eu
scheme_count: 1
schemes:
- bearerFormat: vk_live_ API key
  name: apiKey
  scheme: bearer
  sources:
  - openapi/verkanto-eu-openapi.yml
  type: http
slug: verkanto-eu-authentication
source_filename: verkanto-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/verkanto-eu-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: vk_live_ API key\n  sources:\n  - openapi/verkanto-eu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/verkanto-eu/authentication/verkanto-eu-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Invoicing
- VAT
- Tax
- EU
- Freelancers
- Billing
---
