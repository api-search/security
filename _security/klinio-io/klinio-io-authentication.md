---
anonymous_access: false
api_key_in: []
api_specs:
- filename: klinio-io-account-api-openapi.yml
  format: yaml
  label: Klinio Account API
  slug: klinio-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klinio-io/openapi/klinio-io-account-api-openapi.yml
- filename: klinio-io-searches-api-openapi.yml
  format: yaml
  label: Klinio Searches API
  slug: klinio-io-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klinio-io/openapi/klinio-io-searches-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Klinio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Klinio secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Klinio
provider_slug: klinio-io
scheme_count: 1
schemes:
- bearerFormat: kl_live_ followed by 32 characters
  description: 'An API key from https://klinio.io/developers, sent as "Authorization: Bearer kl_live_…".'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/klinio-io-openapi.json
  type: http
slug: klinio-io-authentication
source_filename: klinio-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/klinio-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: kl_live_ followed by 32 characters\n  description: 'An API key from https://klinio.io/developers, sent as \"Authorization: Bearer\n    kl_live_…\".'\n  sources:\n  - openapi/klinio-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/klinio-io/authentication/klinio-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Lead Generation
- Email-Discovery
- Business Intelligence
- Software-as-a-Service
---
