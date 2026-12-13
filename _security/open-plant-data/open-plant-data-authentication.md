---
anonymous_access: false
api_key_in: []
api_specs:
- filename: open-plant-data-company-internal-data-api-openapi.yml
  format: yaml
  label: Open Plant Data Company internal data API
  slug: open-plant-data-company-internal-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-company-internal-data-api-openapi.yml
- filename: open-plant-data-lists-api-openapi.yml
  format: yaml
  label: Open Plant Data Lists API
  slug: open-plant-data-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-lists-api-openapi.yml
- filename: open-plant-data-plants-api-openapi.yml
  format: yaml
  label: Open Plant Data Plants API
  slug: open-plant-data-plants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-plants-api-openapi.yml
- filename: open-plant-data-pos-exports-api-openapi.yml
  format: yaml
  label: Open Plant Data POS Exports API
  slug: open-plant-data-pos-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-pos-exports-api-openapi.yml
- filename: open-plant-data-pos-templates-api-openapi.yml
  format: yaml
  label: Open Plant Data POS Templates API
  slug: open-plant-data-pos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-pos-templates-api-openapi.yml
- filename: open-plant-data-wishlist-api-openapi.yml
  format: yaml
  label: Open Plant Data Wishlist API
  slug: open-plant-data-wishlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-wishlist-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Open Plant Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Open Plant Data secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Open Plant Data
provider_slug: open-plant-data
scheme_count: 1
schemes:
- bearerFormat: Token
  description: 'Use a valid API key in the Authorization header with the Bearer scheme (for example: `Bearer {token}`).'
  name: ApiToken
  scheme: bearer
  sources:
  - openapi/open-plant-data-openapi.json
  type: http
slug: open-plant-data-authentication
source_filename: open-plant-data-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/open-plant-data-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiToken\n  type: http\n  scheme: bearer\n  bearerFormat: Token\n  description: 'Use a valid API key in the Authorization header with the Bearer scheme (for\n    example: `Bearer {token}`).'\n  sources:\n  - openapi/open-plant-data-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/open-plant-data/authentication/open-plant-data-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Horticulture
- Plant Data
- E-Commerce
---
