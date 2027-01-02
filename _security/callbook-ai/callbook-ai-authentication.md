---
anonymous_access: false
api_key_in: []
api_specs:
- filename: callbook-ai-calls-api-openapi.yml
  format: yaml
  label: Callbook AI Calls API
  slug: callbook-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-calls-api-openapi.yml
- filename: callbook-ai-voice-notes-api-openapi.yml
  format: yaml
  label: Callbook AI Voice Notes API
  slug: callbook-ai-voice-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-voice-notes-api-openapi.yml
- filename: callbook-ai-webhooks-api-openapi.yml
  format: yaml
  label: Callbook AI Webhooks API
  slug: callbook-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Callbook AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Callbook AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Callbook AI
provider_slug: callbook-ai
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/callbook-ai-openapi.yml
  type: http
slug: callbook-ai-authentication
source_filename: callbook-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: derived\nsource: openapi/callbook-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/callbook-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/callbook-ai/authentication/callbook-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Collection
- Fintech
---
