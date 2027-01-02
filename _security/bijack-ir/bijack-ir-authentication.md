---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bijack-ir-loadboard-api-openapi.yml
  format: yaml
  label: Bijack Loadboard API
  slug: bijack-ir-loadboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-loadboard-api-openapi.yml
- filename: bijack-ir-blacklist-api-openapi.yml
  format: yaml
  label: Bijack Blacklist API
  slug: bijack-ir-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-blacklist-api-openapi.yml
- filename: bijack-ir-customers-api-openapi.yml
  format: yaml
  label: Bijack Customers API
  slug: bijack-ir-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-customers-api-openapi.yml
- filename: bijack-ir-detention-api-openapi.yml
  format: yaml
  label: Bijack Detention API
  slug: bijack-ir-detention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-detention-api-openapi.yml
- filename: bijack-ir-pricing-api-openapi.yml
  format: yaml
  label: Bijack Pricing API
  slug: bijack-ir-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-pricing-api-openapi.yml
- filename: bijack-ir-cargo-api-openapi.yml
  format: yaml
  label: Bijack Cargo API
  slug: bijack-ir-cargo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-cargo-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Bijack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bijack secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Bijack
provider_slug: bijack-ir
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/bijack-ir-openapi.yml
  type: http
slug: bijack-ir-authentication
source_filename: bijack-ir-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-02'\nmethod: derived\nsource: openapi/bijack-ir-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/bijack-ir-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bijack-ir/authentication/bijack-ir-authentication.yml
summary_line: http · 1 scheme
tags:
- Logistics
- Freight
- Transportation
- Marketplace
- Iran
---
