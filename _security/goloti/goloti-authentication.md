---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: goloti-interchange-api-openapi.yml
  format: yaml
  label: Loti AI Interchange API
  slug: goloti-interchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goloti/openapi/goloti-interchange-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Loti AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loti AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Loti AI
provider_slug: goloti
scheme_count: 1
schemes:
- description: API key issued for Interchange; reach out to Loti to obtain an API key.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/goloti-interchange-openapi.yml
  type: apiKey
slug: goloti-authentication
source_filename: goloti-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/goloti-interchange-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key issued for Interchange; reach out to Loti to obtain an API key.\n  sources:\n  - openapi/goloti-interchange-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/goloti/authentication/goloti-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Deepfake Detection
- Digital Identity
- Identity Protection
- Likeness Licensing
- Content Takedown
- Privacy
---
