---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: green-web-foundation-api-token-auth-api-openapi.yml
  format: yaml
  label: Green Web Foundation API Token Auth API
  slug: green-web-foundation-api-token-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-api-token-auth-api-openapi.yml
- filename: green-web-foundation-as-network-api-openapi.yml
  format: yaml
  label: Green Web Foundation AS Network API
  slug: green-web-foundation-as-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-as-network-api-openapi.yml
- filename: green-web-foundation-batch-api-openapi.yml
  format: yaml
  label: Green Web Foundation Batch API
  slug: green-web-foundation-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-batch-api-openapi.yml
- filename: green-web-foundation-data-api-openapi.yml
  format: yaml
  label: Green Web Foundation Data API
  slug: green-web-foundation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-data-api-openapi.yml
- filename: green-web-foundation-greencheck-api-openapi.yml
  format: yaml
  label: Green Web Foundation Greencheck API
  slug: green-web-foundation-greencheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-greencheck-api-openapi.yml
- filename: green-web-foundation-greencheckmulti-api-openapi.yml
  format: yaml
  label: Green Web Foundation Greencheckmulti API
  slug: green-web-foundation-greencheckmulti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-greencheckmulti-api-openapi.yml
- filename: green-web-foundation-ip-carbon-intensity-api-openapi.yml
  format: yaml
  label: Green Web Foundation IP Carbon Intensity API
  slug: green-web-foundation-ip-carbon-intensity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-ip-carbon-intensity-api-openapi.yml
- filename: green-web-foundation-ip-range-api-openapi.yml
  format: yaml
  label: Green Web Foundation IP Range API
  slug: green-web-foundation-ip-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-ip-range-api-openapi.yml
- filename: green-web-foundation-json-schema-api-openapi.yml
  format: yaml
  label: Green Web Foundation Json Schema API
  slug: green-web-foundation-json-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-json-schema-api-openapi.yml
- filename: green-web-foundation-validate-api-openapi.yml
  format: yaml
  label: Green Web Foundation Validate API
  slug: green-web-foundation-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-web-foundation/openapi/green-web-foundation-validate-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Green Web Foundation Authentication
name_suffix: Authentication
oauth_flows: []
overview: Green Web Foundation secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Green Web Foundation
provider_slug: green-web-foundation
scheme_count: 2
schemes:
- in: header
  name: APIKeyHeaderAuth
  parameter: X-Api-Key
  sources:
  - openapi/green-web-foundation-carbon-txt-openapi.yml
  type: apiKey
- name: Basic
  scheme: basic
  sources:
  - openapi/green-web-foundation-openapi.yml
  type: http
slug: green-web-foundation-authentication
source_filename: green-web-foundation-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/green-web-foundation-carbon-txt-openapi.yml, openapi/green-web-foundation-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeaderAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/green-web-foundation-carbon-txt-openapi.yml\n- name: Basic\n  type: http\n  scheme: basic\n  sources:\n  - openapi/green-web-foundation-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/green-web-foundation/authentication/green-web-foundation-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Sustainability
- Green Hosting
- Carbon Emissions
- Climate
- Open Data
- Non-Profit
---
