---
anonymous_access: false
api_key_in: []
api_specs:
- filename: widewired-com-account-api-openapi.yml
  format: yaml
  label: widewired-com Account API
  slug: widewired-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widewired-com/openapi/widewired-com-account-api-openapi.yml
- filename: widewired-com-billing-api-openapi.yml
  format: yaml
  label: widewired-com Billing API
  slug: widewired-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widewired-com/openapi/widewired-com-billing-api-openapi.yml
- filename: widewired-com-controller-api-openapi.yml
  format: yaml
  label: widewired-com Controller API
  slug: widewired-com-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widewired-com/openapi/widewired-com-controller-api-openapi.yml
- filename: widewired-com-livechat-api-openapi.yml
  format: yaml
  label: widewired-com Livechat API
  slug: widewired-com-livechat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widewired-com/openapi/widewired-com-livechat-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: widewired-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: widewired-com secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: widewired-com
provider_slug: widewired-com
scheme_count: 1
schemes:
- bearerFormat: wwk_ API key
  description: 'Account API key sent as Authorization: Bearer <API_KEY>; x-api-key-permission is the permission required (read, or manage which includes read).'
  name: accountAPIKey
  scheme: bearer
  sources:
  - openapi/widewired-com-openapi.json
  type: http
slug: widewired-com-authentication
source_filename: widewired-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/widewired-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: accountAPIKey\n  type: http\n  scheme: bearer\n  bearerFormat: wwk_ API key\n  description: 'Account API key sent as Authorization: Bearer <API_KEY>; x-api-key-permission\n    is the permission required (read, or manage which includes read).'\n  sources:\n  - openapi/widewired-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/widewired-com/authentication/widewired-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
