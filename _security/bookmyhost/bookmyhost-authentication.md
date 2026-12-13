---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bookmyhost-public-openapi.json
  format: json
  label: BookMyHost API
  slug: bookmyhost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookmyhost/openapi/_original/bookmyhost-public-openapi.json
- filename: bookmyhost-ai-inference-openapi.yml
  format: yaml
  label: BookMyHost AI Inference API
  slug: bookmyhost-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookmyhost/openapi/bookmyhost-ai-inference-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Blazing Bullet Private Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blazing Bullet Private Limited secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Blazing Bullet Private Limited
provider_slug: bookmyhost
scheme_count: 1
schemes:
- description: 'Your BookMyHost API key, sent as `Authorization: Bearer sk-...`. Create keys at https://my.bookmyhost.com/maas.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/bookmyhost-ai-inference-openapi.yml
  type: http
slug: bookmyhost-authentication
source_filename: bookmyhost-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/bookmyhost-ai-inference-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your BookMyHost API key, sent as `Authorization: Bearer sk-...`. Create keys\n    at https://my.bookmyhost.com/maas.'\n  sources:\n  - openapi/bookmyhost-ai-inference-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bookmyhost/authentication/bookmyhost-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cloud
- Hosting
- VPS
- India
---
