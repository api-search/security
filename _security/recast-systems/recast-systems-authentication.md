---
anonymous_access: false
api_key_in: []
api_specs:
- filename: recast-systems-delivery-api-openapi.yml
  format: yaml
  label: Recast Systems Delivery API
  slug: recast-systems-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-delivery-api-openapi.yml
- filename: recast-systems-keys-api-openapi.yml
  format: yaml
  label: Recast Systems Keys API
  slug: recast-systems-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-keys-api-openapi.yml
- filename: recast-systems-public-api-openapi.yml
  format: yaml
  label: Recast Systems Public API
  slug: recast-systems-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-public-api-openapi.yml
- filename: recast-systems-runs-api-openapi.yml
  format: yaml
  label: Recast Systems Runs API
  slug: recast-systems-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-runs-api-openapi.yml
- filename: recast-systems-setups-api-openapi.yml
  format: yaml
  label: Recast Systems Setups API
  slug: recast-systems-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-setups-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Recast Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recast Systems declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Recast Systems
provider_slug: recast-systems
scheme_count: 2
schemes:
- header: 'Authorization: Bearer woof_...'
  key_format: woof_<id>_<secret>
  name: apiKey
  note: Reading scheduled city forecasts, storm lists, and follow targets requires any valid API key with no specific scope. Keys are created under Settings > API keys after confirming email and purchasing credits.
  scheme: bearer
  scopes:
  - description: Request quotes; list and inspect runs, events, manifests, and ensembles; download maps, soundings, and files; read usage and account balance
    name: runs:read
  - description: Launch and cancel runs
    name: runs:write
  type: http
- in: cookie
  name: session
  note: Website sign-in session (__Secure- prefixed on https); the only credential that can manage API keys and limits.
  parameter: better-auth.session_token
  type: apiKey
slug: recast-systems-authentication
source_filename: recast-systems-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: WOOF API authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://woof.recastsystems.com/docs/api\ndocs: https://woof.recastsystems.com/docs/api\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer woof_...'\n  key_format: woof_<id>_<secret>\n  scopes:\n  - name: runs:read\n    description: Request quotes; list and inspect runs, events, manifests, and ensembles; download maps, soundings,\n      and files; read usage and account balance\n  - name: runs:write\n    description: Launch and cancel runs\n  note: Reading scheduled city forecasts, storm lists, and follow targets requires any valid API key with no specific\n    scope. Keys are created under Settings > API keys after confirming email and purchasing credits.\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: better-auth.session_token\n  note: Website sign-in session (__Secure- prefixed on https); the only credential that can manage API keys and\n\
  \    limits.\nkey_management:\n  expiry: expiresInDays on key creation\n  rotation: rotateApiKey\n  per_key_spend_caps: true\n  webhook_secret: whsec_... per key, rotateWebhookSecret\n"
source_yaml_url: https://artifacts.apis.io/recast-systems/authentication/recast-systems-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Weather
- Weather Modification
- Cloud Seeding
- Numerical Weather Prediction
- GPU
- Forecasting
- Open Source
---
