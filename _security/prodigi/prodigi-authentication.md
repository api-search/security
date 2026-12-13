---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: prodigi-orders-api-openapi.yml
  format: yaml
  label: Prodigi Orders API
  slug: prodigi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-orders-api-openapi.yml
- filename: prodigi-products-api-openapi.yml
  format: yaml
  label: Prodigi Products API
  slug: prodigi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-products-api-openapi.yml
- filename: prodigi-quotes-api-openapi.yml
  format: yaml
  label: Prodigi Quotes API
  slug: prodigi-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-quotes-api-openapi.yml
- filename: prodigi-assets-api-openapi.yml
  format: yaml
  label: Prodigi Assets API
  slug: prodigi-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-assets-api-openapi.yml
- filename: prodigi-billing-api-openapi.yml
  format: yaml
  label: Prodigi Billing API
  slug: prodigi-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-billing-api-openapi.yml
- filename: prodigi-catalogue-api-openapi.yml
  format: yaml
  label: Prodigi Catalogue API
  slug: prodigi-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-catalogue-api-openapi.yml
- filename: prodigi-configuration-api-openapi.yml
  format: yaml
  label: Prodigi Configuration API
  slug: prodigi-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-configuration-api-openapi.yml
- filename: prodigi-sales-channels-api-openapi.yml
  format: yaml
  label: Prodigi Sales Channels API
  slug: prodigi-sales-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-sales-channels-api-openapi.yml
- filename: prodigi-shipments-api-openapi.yml
  format: yaml
  label: Prodigi Shipments API
  slug: prodigi-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-shipments-api-openapi.yml
- filename: prodigi-webhooks-api-openapi.yml
  format: yaml
  label: Prodigi Webhooks API
  slug: prodigi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Prodigi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prodigi secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Prodigi
provider_slug: prodigi
scheme_count: 1
schemes:
- description: Your Prodigi API key, sent in the X-API-Key header on every request.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/prodigi-openapi.yml
  type: apiKey
slug: prodigi-authentication
source_filename: prodigi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/prodigi-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your Prodigi API key, sent in the X-API-Key header on every request.\n  sources:\n  - openapi/prodigi-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/prodigi/authentication/prodigi-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Print on Demand
- Printing
- Dropshipping
- Fulfillment
- E-Commerce
---
