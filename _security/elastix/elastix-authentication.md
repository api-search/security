---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elastix-health-api-openapi.yml
  format: yaml
  label: Elastix Health API
  slug: elastix-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-health-api-openapi.yml
- filename: elastix-models-api-openapi.yml
  format: yaml
  label: Elastix Models API
  slug: elastix-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-models-api-openapi.yml
- filename: elastix-chat-completions-api-openapi.yml
  format: yaml
  label: Elastix Chat Completions API
  slug: elastix-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Elastix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elastix secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Elastix
provider_slug: elastix
scheme_count: 1
schemes:
- description: 'Your Elastix API key, sent as `Authorization: Bearer <key>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/elastix-openapi.json
  type: http
slug: elastix-authentication
source_filename: elastix-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/elastix-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your Elastix API key, sent as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/elastix-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/elastix/authentication/elastix-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
