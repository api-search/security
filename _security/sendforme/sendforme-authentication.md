---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendforme-account-api-openapi.yml
  format: yaml
  label: SendForMe Account API
  slug: sendforme-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-account-api-openapi.yml
- filename: sendforme-addresses-api-openapi.yml
  format: yaml
  label: SendForMe Addresses API
  slug: sendforme-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-addresses-api-openapi.yml
- filename: sendforme-guides-api-openapi.yml
  format: yaml
  label: SendForMe Guides API
  slug: sendforme-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-guides-api-openapi.yml
- filename: sendforme-letters-api-openapi.yml
  format: yaml
  label: SendForMe Letters API
  slug: sendforme-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-letters-api-openapi.yml
- filename: sendforme-pricing-api-openapi.yml
  format: yaml
  label: SendForMe Pricing API
  slug: sendforme-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-pricing-api-openapi.yml
- filename: sendforme-setups-api-openapi.yml
  format: yaml
  label: SendForMe Setups API
  slug: sendforme-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-setups-api-openapi.yml
- filename: sendforme-u-api-openapi.yml
  format: yaml
  label: SendForMe U API
  slug: sendforme-u-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-u-api-openapi.yml
- filename: sendforme-uploads-api-openapi.yml
  format: yaml
  label: SendForMe Uploads API
  slug: sendforme-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-uploads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SendForMe Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendForMe secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SendForMe
provider_slug: sendforme
scheme_count: 1
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/sendforme-openapi.json
  type: http
slug: sendforme-authentication
source_filename: sendforme-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/sendforme-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/sendforme-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sendforme/authentication/sendforme-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Mail
- Automation
- Legal
---
