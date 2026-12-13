---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: postcache-dev-credits-api-openapi.yml
  format: yaml
  label: postcache Credits API
  slug: postcache-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcache-dev/openapi/postcache-dev-credits-api-openapi.yml
- filename: postcache-dev-m-api-openapi.yml
  format: yaml
  label: postcache M API
  slug: postcache-dev-m-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcache-dev/openapi/postcache-dev-m-api-openapi.yml
- filename: postcache-dev-media-api-openapi.yml
  format: yaml
  label: postcache Media API
  slug: postcache-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcache-dev/openapi/postcache-dev-media-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: postcache Authentication
name_suffix: Authentication
oauth_flows: []
overview: postcache secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: postcache
provider_slug: postcache-dev
scheme_count: 2
schemes:
- description: pc_live_... early-access key
  name: bearer
  scheme: bearer
  sources:
  - openapi/postcache-dev-openapi.json
  type: http
- description: One-time token from a pay-per-use upload answer; reads and deletes that one file
  in: header
  name: deleteToken
  parameter: x-delete-token
  sources:
  - openapi/postcache-dev-openapi.json
  type: apiKey
slug: postcache-dev-authentication
source_filename: postcache-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/postcache-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: pc_live_... early-access key\n  sources:\n  - openapi/postcache-dev-openapi.json\n- name: deleteToken\n  type: apiKey\n  in: header\n  parameter: x-delete-token\n  description: One-time token from a pay-per-use upload answer; reads and deletes that one file\n  sources:\n  - openapi/postcache-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/postcache-dev/authentication/postcache-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Media
- Artificial Intelligence
- Hosting
- Payments
---
