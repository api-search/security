---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: storelift-net-account-api-openapi.yml
  format: yaml
  label: Storelift Account API
  slug: storelift-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-account-api-openapi.yml
- filename: storelift-net-actions-api-openapi.yml
  format: yaml
  label: Storelift Actions API
  slug: storelift-net-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-actions-api-openapi.yml
- filename: storelift-net-apps-api-openapi.yml
  format: yaml
  label: Storelift Apps API
  slug: storelift-net-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-apps-api-openapi.yml
- filename: storelift-net-growth-api-openapi.yml
  format: yaml
  label: Storelift Growth API
  slug: storelift-net-growth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-growth-api-openapi.yml
- filename: storelift-net-hive-api-openapi.yml
  format: yaml
  label: Storelift Hive API
  slug: storelift-net-hive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storelift-net/openapi/storelift-net-hive-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Storelift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Storelift secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Storelift
provider_slug: storelift-net
scheme_count: 2
schemes:
- description: API key (`sl_live_…`, `sl_test_…`) or an OAuth access token.
  name: bearer
  scheme: bearer
  sources:
  - openapi/storelift-net-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/storelift-net-openapi.yml
  type: apiKey
slug: storelift-net-authentication
source_filename: storelift-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/storelift-net-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key (`sl_live_…`, `sl_test_…`) or an OAuth access token.\n  sources:\n  - openapi/storelift-net-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/storelift-net-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/storelift-net/authentication/storelift-net-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- ASO
- Keyword Tracking
- App Intelligence
- Apple Ads Management
- Chrome Extension
- iPhone App
---
