---
anonymous_access: false
api_key_in: []
api_specs:
- filename: recordwirehq-com-businesses-api-openapi.yml
  format: yaml
  label: Recordwire Businesses API
  slug: recordwirehq-com-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-businesses-api-openapi.yml
- filename: recordwirehq-com-events-api-openapi.yml
  format: yaml
  label: Recordwire Events API
  slug: recordwirehq-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-events-api-openapi.yml
- filename: recordwirehq-com-sources-api-openapi.yml
  format: yaml
  label: Recordwire Sources API
  slug: recordwirehq-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-sources-api-openapi.yml
- filename: recordwirehq-com-subscriptions-api-openapi.yml
  format: yaml
  label: Recordwire Subscriptions API
  slug: recordwirehq-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-subscriptions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Recordwire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Recordwire secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Recordwire
provider_slug: recordwirehq-com
scheme_count: 1
schemes:
- description: A key shaped `rk_live_` plus 40 lowercase hex characters.
  name: bearer
  scheme: bearer
  sources:
  - openapi/recordwirehq-com-openapi.json
  type: http
slug: recordwirehq-com-authentication
source_filename: recordwirehq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/recordwirehq-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A key shaped `rk_live_` plus 40 lowercase hex characters.\n  sources:\n  - openapi/recordwirehq-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/recordwirehq-com/authentication/recordwirehq-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Business Data
- Company Formation
- Webhook
- Market Intelligence
- KYB
- State Records
---
