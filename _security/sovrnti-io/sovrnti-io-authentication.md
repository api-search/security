---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sovrnti-io-builders-api-openapi.yml
  format: yaml
  label: Sovrnti Builders API
  slug: sovrnti-io-builders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-builders-api-openapi.yml
- filename: sovrnti-io-geographies-api-openapi.yml
  format: yaml
  label: Sovrnti Geographies API
  slug: sovrnti-io-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-geographies-api-openapi.yml
- filename: sovrnti-io-markets-api-openapi.yml
  format: yaml
  label: Sovrnti Markets API
  slug: sovrnti-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-markets-api-openapi.yml
- filename: sovrnti-io-products-api-openapi.yml
  format: yaml
  label: Sovrnti Products API
  slug: sovrnti-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-products-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sovrnti Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sovrnti secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sovrnti
provider_slug: sovrnti-io
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sovrnti-io-openapi.yaml
  type: http
slug: sovrnti-io-authentication
source_filename: sovrnti-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/sovrnti-io-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/sovrnti-io-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/sovrnti-io/authentication/sovrnti-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Sovereign
- Benchmarking
- Artificial Intelligence
- Decision Support
- Technology
---
