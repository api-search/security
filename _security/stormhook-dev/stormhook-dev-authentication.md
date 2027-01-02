---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: stormhook-dev-account-api-openapi.yml
  format: yaml
  label: StormHook Account API
  slug: stormhook-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-account-api-openapi.yml
- filename: stormhook-dev-alerts-api-openapi.yml
  format: yaml
  label: StormHook Alerts API
  slug: stormhook-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-alerts-api-openapi.yml
- filename: stormhook-dev-carriers-api-openapi.yml
  format: yaml
  label: StormHook Carriers API
  slug: stormhook-dev-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-carriers-api-openapi.yml
- filename: stormhook-dev-hail-api-openapi.yml
  format: yaml
  label: StormHook Hail API
  slug: stormhook-dev-hail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-hail-api-openapi.yml
- filename: stormhook-dev-webhooks-api-openapi.yml
  format: yaml
  label: StormHook Webhooks API
  slug: stormhook-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormhook-dev/openapi/stormhook-dev-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: StormHook Authentication
name_suffix: Authentication
oauth_flows: []
overview: StormHook secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StormHook
provider_slug: stormhook-dev
scheme_count: 2
schemes:
- description: 'Authorization: Bearer <key>. Free key: POST /v1/signup or https://stormhook.dev/docs'
  name: bearer
  scheme: bearer
  sources:
  - openapi/stormhook-dev-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/stormhook-dev-openapi.yml
  type: apiKey
slug: stormhook-dev-authentication
source_filename: stormhook-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/stormhook-dev-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <key>. Free key: POST /v1/signup or https://stormhook.dev/docs'\n  sources:\n  - openapi/stormhook-dev-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/stormhook-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stormhook-dev/authentication/stormhook-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Weather
- Hail
- Severe Weather
- NOAA
- NWS Alerts
- FMCSA
- Trucking
- Carrier
- Insurance
- Roofing
- Webhook
- MCP
---
