---
anonymous_access: false
api_key_in: []
api_specs:
- filename: selah-fyi-quotes-api-openapi.yml
  format: yaml
  label: Selah Quotes API
  slug: selah-fyi-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selah-fyi/openapi/selah-fyi-quotes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Selah Authentication
name_suffix: Authentication
oauth_flows: []
overview: Selah secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Selah
provider_slug: selah-fyi
scheme_count: 1
schemes:
- description: 'API key generated at selah.fyi/settings. Format: sk_selah_<32-hex-chars>'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/selah-fyi-openapi.json
  type: http
slug: selah-fyi-authentication
source_filename: selah-fyi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/selah-fyi-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key generated at selah.fyi/settings. Format: sk_selah_<32-hex-chars>'\n  sources:\n  - openapi/selah-fyi-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/selah-fyi/authentication/selah-fyi-authentication.yml
summary_line: http · 1 scheme
tags:
- Pricing
- Brand Deals
---
