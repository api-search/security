---
anonymous_access: false
api_key_in: []
api_specs:
- filename: igli-app-conversions-api-openapi.yml
  format: yaml
  label: igli.app Conversions API
  slug: igli-app-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-conversions-api-openapi.yml
- filename: igli-app-profiles-api-openapi.yml
  format: yaml
  label: igli.app Profiles API
  slug: igli-app-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-profiles-api-openapi.yml
- filename: igli-app-webhooks-api-openapi.yml
  format: yaml
  label: igli.app Webhooks API
  slug: igli-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: igli.app Authentication
name_suffix: Authentication
oauth_flows: []
overview: igli.app secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: igli.app
provider_slug: igli-app
scheme_count: 1
schemes:
- bearerFormat: igli_live_…
  description: An igli API key, created on the API keys page of your igli account.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/igli-app-openapi.json
  type: http
slug: igli-app-authentication
source_filename: igli-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/igli-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: igli_live_…\n  description: An igli API key, created on the API keys page of your igli account.\n  sources:\n  - openapi/igli-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/igli-app/authentication/igli-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Content Conversion
- Instagram
- LinkedIn
---
