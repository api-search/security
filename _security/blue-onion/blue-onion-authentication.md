---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blue-onion-gift-cards-api-openapi.yml
  format: yaml
  label: Blue Onion Gift Cards API
  slug: blue-onion-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-onion/openapi/blue-onion-gift-cards-api-openapi.yml
- filename: blue-onion-health-api-openapi.yml
  format: yaml
  label: Blue Onion Health API
  slug: blue-onion-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-onion/openapi/blue-onion-health-api-openapi.yml
- filename: blue-onion-orders-api-openapi.yml
  format: yaml
  label: Blue Onion Orders API
  slug: blue-onion-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-onion/openapi/blue-onion-orders-api-openapi.yml
- filename: blue-onion-payments-api-openapi.yml
  format: yaml
  label: Blue Onion Payments API
  slug: blue-onion-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-onion/openapi/blue-onion-payments-api-openapi.yml
- filename: blue-onion-refunds-api-openapi.yml
  format: yaml
  label: Blue Onion Refunds API
  slug: blue-onion-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blue-onion/openapi/blue-onion-refunds-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Blue Onion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blue Onion secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Blue Onion
provider_slug: blue-onion
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/blue-onion-openapi.json
  type: http
slug: blue-onion-authentication
source_filename: blue-onion-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/blue-onion-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/blue-onion-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/blue-onion/authentication/blue-onion-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- E-Commerce
- Financial Intelligence
- AI Analytics
- Data-Reconciliation
---
