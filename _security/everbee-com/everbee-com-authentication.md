---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: everbee-com-keywords-api-openapi.yml
  format: yaml
  label: EverBee Keywords API
  slug: everbee-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-keywords-api-openapi.yml
- filename: everbee-com-listings-api-openapi.yml
  format: yaml
  label: EverBee Listings API
  slug: everbee-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-listings-api-openapi.yml
- filename: everbee-com-product-ideas-api-openapi.yml
  format: yaml
  label: EverBee Product Ideas API
  slug: everbee-com-product-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-product-ideas-api-openapi.yml
- filename: everbee-com-shops-api-openapi.yml
  format: yaml
  label: EverBee Shops API
  slug: everbee-com-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-shops-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: EverBee Authentication
name_suffix: Authentication
oauth_flows: []
overview: EverBee secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: EverBee
provider_slug: everbee-com
scheme_count: 2
schemes:
- description: Application identifier from the EverBee Dev Portal. Send on every request with `client_secret`.
  in: header
  name: ClientIDAuth
  parameter: client_id
  sources:
  - openapi/everbee-com-openapi.yml
  type: apiKey
- description: Application secret from the EverBee Dev Portal. Used with `client_id` to resolve the installing user and apply plan-based data visibility.
  in: header
  name: ClientSecretAuth
  parameter: client_secret
  sources:
  - openapi/everbee-com-openapi.yml
  type: apiKey
slug: everbee-com-authentication
source_filename: everbee-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/everbee-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ClientIDAuth\n  type: apiKey\n  in: header\n  parameter: client_id\n  description: Application identifier from the EverBee Dev Portal. Send on every request with\n    `client_secret`.\n  sources:\n  - openapi/everbee-com-openapi.yml\n- name: ClientSecretAuth\n  type: apiKey\n  in: header\n  parameter: client_secret\n  description: Application secret from the EverBee Dev Portal. Used with `client_id` to resolve\n    the installing user and apply plan-based data visibility.\n  sources:\n  - openapi/everbee-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/everbee-com/authentication/everbee-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- SaaS
- E-commerce
- Analytics
- Etsy
- Product Research
---
