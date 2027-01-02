---
anonymous_access: false
api_key_in: []
api_specs:
- filename: formless-account-management-api-openapi.yml
  format: yaml
  label: Formless Account Management API
  slug: formless-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formless/openapi/formless-account-management-api-openapi.yml
- filename: formless-payouts-api-openapi.yml
  format: yaml
  label: Formless Payouts API
  slug: formless-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formless/openapi/formless-payouts-api-openapi.yml
- filename: formless-revenue-sharing-api-openapi.yml
  format: yaml
  label: Formless Revenue Sharing API
  slug: formless-revenue-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formless/openapi/formless-revenue-sharing-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Formless Authentication
name_suffix: Authentication
oauth_flows: []
overview: Formless secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Formless
provider_slug: formless
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: JWT token with Unique ID identification
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/formless-openapi.json
  type: http
slug: formless-authentication
source_filename: formless-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/formless-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT token with Unique ID identification\n  sources:\n  - openapi/formless-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/formless/authentication/formless-authentication.yml
summary_line: http · 1 scheme
tags:
- Smart Contracts
- Payments
- Revenue Sharing
- Blockchain
---
