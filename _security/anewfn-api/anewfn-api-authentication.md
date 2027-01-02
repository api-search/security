---
anonymous_access: false
api_key_in: []
api_specs:
- filename: anewfn-api-openapi.yml
  format: yaml
  label: aNewFN Market Data API
  slug: anewfn-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anewfn-api/openapi/anewfn-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: aNewFN Authentication
name_suffix: Authentication
oauth_flows: []
overview: aNewFN secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: aNewFN
provider_slug: anewfn-api
scheme_count: 1
schemes:
- description: 'Authorization: Bearer <token>. Create a token at https://anewfn.com/api/tokens (needs an aNEWfn account).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/anewfn-api-openapi.yml
  type: http
slug: anewfn-api-authentication
source_filename: anewfn-api-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/anewfn-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <token>. Create a token at https://anewfn.com/api/tokens\n    (needs an aNEWfn account).'\n  sources:\n  - openapi/anewfn-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/anewfn-api/authentication/anewfn-api-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Finance
- Market Data
- Real-Time
- Free
---
