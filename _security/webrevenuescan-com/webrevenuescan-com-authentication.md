---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: webrevenuescan-com-account-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Account API
  slug: webrevenuescan-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-account-api-openapi.yml
- filename: webrevenuescan-com-jobs-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Jobs API
  slug: webrevenuescan-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-jobs-api-openapi.yml
- filename: webrevenuescan-com-meta-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Meta API
  slug: webrevenuescan-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-meta-api-openapi.yml
- filename: webrevenuescan-com-scans-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Scans API
  slug: webrevenuescan-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-scans-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: WebRevenue Scan Authentication
name_suffix: Authentication
oauth_flows: []
overview: WebRevenue Scan secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: WebRevenue Scan
provider_slug: webrevenuescan-com
scheme_count: 3
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/webrevenuescan-com-openapi.json
  type: apiKey
- description: 'Authorization: Bearer sv_live_...'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/webrevenuescan-com-openapi.json
  type: http
- description: Only when calling through RapidAPI (the RapidAPI gateway authenticates and forwards).
  in: header
  name: RapidAPI
  parameter: X-RapidAPI-Key
  sources:
  - openapi/webrevenuescan-com-openapi.json
  type: apiKey
slug: webrevenuescan-com-authentication
source_filename: webrevenuescan-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/webrevenuescan-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/webrevenuescan-com-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer sv_live_...'\n  sources:\n  - openapi/webrevenuescan-com-openapi.json\n- name: RapidAPI\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Key\n  description: Only when calling through RapidAPI (the RapidAPI gateway authenticates and forwards).\n  sources:\n  - openapi/webrevenuescan-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webrevenuescan-com/authentication/webrevenuescan-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Web Revenue
- SEO
- Marketing
- Local Business
- Website Audit
---
