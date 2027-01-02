---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hresyurii-com-openapi.yml
  format: yaml
  label: HRES API v2
  slug: hres-api-v2
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hresyurii-com/openapi/hresyurii-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: HRES Authentication
name_suffix: Authentication
oauth_flows: []
overview: HRES secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HRES
provider_slug: hresyurii-com
scheme_count: 2
schemes:
- description: Your HRES API key (`hres_…`) from https://api.hresyurii.com/keys — the same keys as v1.
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/hresyurii-com-openapi.yml
  type: apiKey
- description: 'The same key as `Authorization: Bearer <key>`. When both headers are present, `X-Api-Key` is used.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/hresyurii-com-openapi.yml
  type: http
slug: hresyurii-com-authentication
source_filename: hresyurii-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/hresyurii-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your HRES API key (`hres_…`) from https://api.hresyurii.com/keys — the same keys\n    as v1.\n  sources:\n  - openapi/hresyurii-com-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The same key as `Authorization: Bearer <key>`. When both headers are present,\n    `X-Api-Key` is used.'\n  sources:\n  - openapi/hresyurii-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/hresyurii-com/authentication/hresyurii-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Background Removal
- Image Processing
- E-Commerce
- Product Photography
- Artificial Intelligence
- Image
---
