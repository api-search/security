---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: white-label-loyalty-openapi.yml
  format: yaml
  label: White Label Loyalty Rewards API
  slug: white-label-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/white-label-loyalty/openapi/white-label-loyalty-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: White Label Loyalty Authentication
name_suffix: Authentication
oauth_flows: []
overview: White Label Loyalty secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: White Label Loyalty
provider_slug: white-label-loyalty
scheme_count: 2
schemes:
- description: Tenant API key sent as the `X-Api-Key` header. It selects and authenticates the tenant and is required on **every** request, including those that also send a bearer token.
  in: header
  name: apiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/white-label-loyalty-openapi.yml
  type: apiKey
- description: 'Administrative access token sent as `Authorization: Bearer <access_token>`. When an operation accepts an admin token, the permission(s) that token must hold are published as the `x-required-scope` extension (colon form, e.g. `read:tiers`).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/white-label-loyalty-openapi.yml
  type: http
slug: white-label-loyalty-authentication
source_filename: white-label-loyalty-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/white-label-loyalty-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Tenant API key sent as the `X-Api-Key` header. It selects and authenticates the\n    tenant and is required on **every** request, including those that also send a bearer token.\n  sources:\n  - openapi/white-label-loyalty-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Administrative access token sent as `Authorization: Bearer <access_token>`.\n    When an operation accepts an admin token, the permission(s) that token must hold are published\n    as the `x-required-scope` extension (colon form, e.g. `read:tiers`).'\n  sources:\n  - openapi/white-label-loyalty-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/white-label-loyalty/authentication/white-label-loyalty-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Loyalty
- Enterprise
- Platform
---
