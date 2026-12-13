---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arsel-ai-openapi.yml
  format: yaml
  label: Arsel API
  slug: arsel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arsel-ai/openapi/arsel-ai-openapi.yml
auth_types:
- bearer
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Arsel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arsel secures its APIs with bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Arsel
provider_slug: arsel-ai
scheme_count: 1
schemes:
- name: bearerAuth
  sources:
  - openapi/arsel-ai-openapi.yml
  type: bearer
slug: arsel-ai-authentication
source_filename: arsel-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/arsel-ai-openapi.yml\nsummary:\n  types:\n  - bearer\nschemes:\n- name: bearerAuth\n  type: bearer\n  sources:\n  - openapi/arsel-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/arsel-ai/authentication/arsel-ai-authentication.yml
summary_line: bearer · 1 scheme
tags:
- Company
- Email Marketing
- Artificial Intelligence
- Automation
- Software-as-a-Service
---
