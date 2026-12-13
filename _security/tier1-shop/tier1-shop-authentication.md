---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tier1-shop-openapi.json
  format: json
  label: Tier1 Shop API
  slug: tier1-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tier1-shop/openapi/tier1-shop-openapi.json
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tier1 Shop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tier1 Shop secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tier1 Shop
provider_slug: tier1-shop
scheme_count: 1
schemes:
- bearerFormat: t1c_sk_…
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/tier1-shop-openapi.json
  type: http
slug: tier1-shop-authentication
source_filename: tier1-shop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tier1-shop-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: t1c_sk_…\n  sources:\n  - openapi/tier1-shop-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tier1-shop/authentication/tier1-shop-authentication.yml
summary_line: http · 1 scheme
tags:
- SEO
- PBN
---
