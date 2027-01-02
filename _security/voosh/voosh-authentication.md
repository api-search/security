---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: voosh-dispute-manager-api-api-openapi.yml
  format: yaml
  label: Voosh Dispute Manager API
  slug: voosh-dispute-manager-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-dispute-manager-api-api-openapi.yml
- filename: voosh-financial-reconciliation-api-api-openapi.yml
  format: yaml
  label: Voosh Financial Reconciliation API
  slug: voosh-financial-reconciliation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-financial-reconciliation-api-api-openapi.yml
- filename: voosh-orders-api-api-openapi.yml
  format: yaml
  label: Voosh Orders API
  slug: voosh-orders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-orders-api-api-openapi.yml
- filename: voosh-partner-authentication-api-openapi.yml
  format: yaml
  label: Voosh Partner Authentication API
  slug: voosh-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-partner-authentication-api-openapi.yml
- filename: voosh-restaurant-details-api-api-openapi.yml
  format: yaml
  label: Voosh Restaurant Details API
  slug: voosh-restaurant-details-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-restaurant-details-api-api-openapi.yml
- filename: voosh-reviews-api-api-openapi.yml
  format: yaml
  label: Voosh Reviews API
  slug: voosh-reviews-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-reviews-api-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Voosh Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voosh secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Voosh
provider_slug: voosh
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/voosh-openapi.yml
  type: apiKey
slug: voosh-authentication
source_filename: voosh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/voosh-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/voosh-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/voosh/authentication/voosh-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Restaurant
- Food Delivery
- Disputes
- Reviews
- Financial Reconciliation
- Order
- Partner API
---
