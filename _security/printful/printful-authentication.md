---
anonymous_access: false
api_key_in: []
api_specs:
- filename: printful-catalog-api-openapi.yml
  format: yaml
  label: Printful Catalog API
  slug: printful-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-catalog-api-openapi.yml
- filename: printful-files-api-openapi.yml
  format: yaml
  label: Printful Files API
  slug: printful-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-files-api-openapi.yml
- filename: printful-mockup-generator-api-openapi.yml
  format: yaml
  label: Printful Mockup Generator API
  slug: printful-mockup-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-mockup-generator-api-openapi.yml
- filename: printful-orders-api-openapi.yml
  format: yaml
  label: Printful Orders API
  slug: printful-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-orders-api-openapi.yml
- filename: printful-shipping-rates-api-openapi.yml
  format: yaml
  label: Printful Shipping Rates API
  slug: printful-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-shipping-rates-api-openapi.yml
- filename: printful-store-products-api-openapi.yml
  format: yaml
  label: Printful Store Products API
  slug: printful-store-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-store-products-api-openapi.yml
- filename: printful-warehouse-api-openapi.yml
  format: yaml
  label: Printful Warehouse API
  slug: printful-warehouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-warehouse-api-openapi.yml
- filename: printful-webhooks-api-openapi.yml
  format: yaml
  label: Printful Webhooks API
  slug: printful-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-webhooks-api-openapi.yml
- filename: printful-approval-sheets-v2-api-openapi.yml
  format: yaml
  label: Printful Approval Sheets v2 API
  slug: printful-approval-sheets-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-approval-sheets-v2-api-openapi.yml
- filename: printful-catalog-v2-api-openapi.yml
  format: yaml
  label: Printful Catalog v2 API
  slug: printful-catalog-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-catalog-v2-api-openapi.yml
- filename: printful-countries-v2-api-openapi.yml
  format: yaml
  label: Printful Countries v2 API
  slug: printful-countries-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-countries-v2-api-openapi.yml
- filename: printful-files-v2-api-openapi.yml
  format: yaml
  label: Printful Files v2 API
  slug: printful-files-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-files-v2-api-openapi.yml
- filename: printful-mockup-generator-v2-api-openapi.yml
  format: yaml
  label: Printful Mockup Generator v2 API
  slug: printful-mockup-generator-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-mockup-generator-v2-api-openapi.yml
- filename: printful-oauth-scopes-v2-api-openapi.yml
  format: yaml
  label: Printful OAuth Scopes v2 API
  slug: printful-oauth-scopes-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-oauth-scopes-v2-api-openapi.yml
- filename: printful-orders-v2-api-openapi.yml
  format: yaml
  label: Printful Orders v2 API
  slug: printful-orders-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-orders-v2-api-openapi.yml
- filename: printful-shipping-rates-v2-api-openapi.yml
  format: yaml
  label: Printful Shipping Rates v2 API
  slug: printful-shipping-rates-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-shipping-rates-v2-api-openapi.yml
- filename: printful-stores-v2-api-openapi.yml
  format: yaml
  label: Printful Stores v2 API
  slug: printful-stores-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-stores-v2-api-openapi.yml
- filename: printful-warehouse-products-v2-api-openapi.yml
  format: yaml
  label: Printful Warehouse Products v2 API
  slug: printful-warehouse-products-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-warehouse-products-v2-api-openapi.yml
- filename: printful-webhook-v2-api-openapi.yml
  format: yaml
  label: Printful Webhook v2 API
  slug: printful-webhook-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-webhook-v2-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Printful Authentication
name_suffix: Authentication
oauth_flows: []
overview: Printful secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Printful
provider_slug: printful
scheme_count: 1
schemes:
- description: OAuth 2.0 access token or private token passed as a Bearer token in the Authorization header. Account-level tokens must also pass the target store via the X-PF-Store-Id header.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/printful-openapi.yml
  type: http
slug: printful-authentication
source_filename: printful-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/printful-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: OAuth 2.0 access token or private token passed as a Bearer token in the Authorization\n    header. Account-level tokens must also pass the target store via the X-PF-Store-Id header.\n  sources:\n  - openapi/printful-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/printful/authentication/printful-authentication.yml
summary_line: http · 1 scheme
tags:
- Print on Demand
- Fulfillment
- E-Commerce
- Dropshipping
- Merchandise
---
