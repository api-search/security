---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qualisend-com-account-api-openapi.yml
  format: yaml
  label: Qualisend Account API
  slug: qualisend-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualisend-com/openapi/qualisend-com-account-api-openapi.yml
- filename: qualisend-com-jobs-api-openapi.yml
  format: yaml
  label: Qualisend Jobs API
  slug: qualisend-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualisend-com/openapi/qualisend-com-jobs-api-openapi.yml
- filename: qualisend-com-verification-api-openapi.yml
  format: yaml
  label: Qualisend Verification API
  slug: qualisend-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualisend-com/openapi/qualisend-com-verification-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Qualisend Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qualisend secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Qualisend
provider_slug: qualisend-com
scheme_count: 1
schemes:
- description: 'Your API key as a Bearer token: `Authorization: Bearer qs_live_...`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/qualisend-com-openapi.yml
  type: http
slug: qualisend-com-authentication
source_filename: qualisend-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qualisend-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key as a Bearer token: `Authorization: Bearer qs_live_...`'\n  sources:\n  - openapi/qualisend-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qualisend-com/authentication/qualisend-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Email Verification
- Marketing
- Software-as-a-Service
- Tools
---
