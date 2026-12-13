---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signalpipe-io-actions-api-openapi.yml
  format: yaml
  label: SignalPipe Actions API
  slug: signalpipe-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-actions-api-openapi.yml
- filename: signalpipe-io-companion-api-openapi.yml
  format: yaml
  label: SignalPipe Companion API
  slug: signalpipe-io-companion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-companion-api-openapi.yml
- filename: signalpipe-io-health-api-openapi.yml
  format: yaml
  label: SignalPipe Health API
  slug: signalpipe-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-health-api-openapi.yml
- filename: signalpipe-io-products-api-openapi.yml
  format: yaml
  label: SignalPipe Products API
  slug: signalpipe-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-products-api-openapi.yml
- filename: signalpipe-io-quiet-hours-api-openapi.yml
  format: yaml
  label: SignalPipe Quiet Hours API
  slug: signalpipe-io-quiet-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-quiet-hours-api-openapi.yml
- filename: signalpipe-io-scout-api-openapi.yml
  format: yaml
  label: SignalPipe Scout API
  slug: signalpipe-io-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-scout-api-openapi.yml
- filename: signalpipe-io-signal-api-openapi.yml
  format: yaml
  label: SignalPipe Signal API
  slug: signalpipe-io-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-signal-api-openapi.yml
- filename: signalpipe-io-stations-api-openapi.yml
  format: yaml
  label: SignalPipe Stations API
  slug: signalpipe-io-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-stations-api-openapi.yml
- filename: signalpipe-io-sync-api-openapi.yml
  format: yaml
  label: SignalPipe Sync API
  slug: signalpipe-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-sync-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SignalPipe Authentication
name_suffix: Authentication
oauth_flows: []
overview: SignalPipe secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SignalPipe
provider_slug: signalpipe-io
scheme_count: 1
schemes:
- description: Your operator key, created on your dashboard at https://signalpipe.io/dashboard.
  name: operatorKey
  scheme: bearer
  sources:
  - openapi/signalpipe-io-openapi.json
  type: http
slug: signalpipe-io-authentication
source_filename: signalpipe-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/signalpipe-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: operatorKey\n  type: http\n  scheme: bearer\n  description: Your operator key, created on your dashboard at https://signalpipe.io/dashboard.\n  sources:\n  - openapi/signalpipe-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/signalpipe-io/authentication/signalpipe-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Buying Intent
- Lead Scoring
- Automation
---
