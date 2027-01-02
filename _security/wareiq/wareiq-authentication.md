---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wareiq-core-api-openapi.yml
  format: yaml
  label: WareIQ Core API
  slug: wareiq-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-core-api-openapi.yml
- filename: wareiq-orders-api-openapi.yml
  format: yaml
  label: WareIQ Orders API
  slug: wareiq-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-orders-api-openapi.yml
- filename: wareiq-products-api-openapi.yml
  format: yaml
  label: WareIQ Products API
  slug: wareiq-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-products-api-openapi.yml
- filename: wareiq-webhooks-api-openapi.yml
  format: yaml
  label: WareIQ Webhooks API
  slug: wareiq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wareiq/openapi/wareiq-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WareIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: WareIQ secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WareIQ
provider_slug: wareiq
scheme_count: 1
schemes:
- description: Published environment sets header Authorization to "Token api_key".
  in: header
  name: apiKeyAuth
  parameter: Authorization
  sources:
  - openapi/wareiq-openapi.yml
  type: apiKey
slug: wareiq-authentication
source_filename: wareiq-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/wareiq-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Published environment sets header Authorization to \"Token api_key\".\n  sources:\n  - openapi/wareiq-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/wareiq/authentication/wareiq-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- E-Commerce
- Fulfillment
- Logistics
- Shipping
- Warehousing
- 3PL
- India
- Order Management
---
