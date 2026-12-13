---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: veriql-app-openapi.yml
  format: yaml
  label: Veriql Risk API
  slug: veriql-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriql-app/openapi/veriql-app-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Veriql Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veriql secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Veriql
provider_slug: veriql-app
scheme_count: 2
schemes:
- description: A prepaid key, `vq_live_...`. Wins if both headers are sent. Get a free instant key at https://veriql.app/api/checkout?pack=free
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/veriql-app-openapi.yml
  type: apiKey
- description: 'The same key as `Authorization: Bearer vq_live_...`. Both headers work; this one is listed because it is what most clients reach for first.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/veriql-app-openapi.yml
  type: http
slug: veriql-app-authentication
source_filename: veriql-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/veriql-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: A prepaid key, `vq_live_...`. Wins if both headers are sent. Get a free instant\n    key at https://veriql.app/api/checkout?pack=free\n  sources:\n  - openapi/veriql-app-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The same key as `Authorization: Bearer vq_live_...`. Both headers work; this\n    one is listed because it is what most clients reach for first.'\n  sources:\n  - openapi/veriql-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/veriql-app/authentication/veriql-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Cryptocurrency
- Security
- Risk Scoring
- Stablecoins
- x402
- Wallets
---
