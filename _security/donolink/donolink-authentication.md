---
anonymous_access: false
api_key_in: []
api_specs:
- filename: donolink-activity-api-openapi.yml
  format: yaml
  label: DonoLink Activity API
  slug: donolink-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-activity-api-openapi.yml
- filename: donolink-alerts-api-openapi.yml
  format: yaml
  label: DonoLink Alerts API
  slug: donolink-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-alerts-api-openapi.yml
- filename: donolink-bot-api-openapi.yml
  format: yaml
  label: DonoLink Bot API
  slug: donolink-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-bot-api-openapi.yml
- filename: donolink-me-api-openapi.yml
  format: yaml
  label: DonoLink Me API
  slug: donolink-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-me-api-openapi.yml
- filename: donolink-stats-api-openapi.yml
  format: yaml
  label: DonoLink Stats API
  slug: donolink-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-stats-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: DonoLink Authentication
name_suffix: Authentication
oauth_flows: []
overview: DonoLink secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DonoLink
provider_slug: donolink
scheme_count: 1
schemes:
- bearerFormat: dl_live_<64 lowercase hex characters>
  description: 'Personal API key with explicit scopes: activity:read, bot:read, bot:write, alerts:write, donations:read. Send as Authorization: Bearer dl_live_... . Existing keys without a stored scope list retain activity:read only. Never place keys in URLs or frontend bundles.'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/donolink-openapi.json
  type: http
slug: donolink-authentication
source_filename: donolink-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/donolink-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: dl_live_<64 lowercase hex characters>\n  description: 'Personal API key with explicit scopes: activity:read, bot:read, bot:write, alerts:write,\n    donations:read. Send as Authorization: Bearer dl_live_... . Existing keys without a stored\n    scope list retain activity:read only. Never place keys in URLs or frontend bundles.'\n  sources:\n  - openapi/donolink-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/donolink/authentication/donolink-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Streaming
- Donations
- Europe
---
