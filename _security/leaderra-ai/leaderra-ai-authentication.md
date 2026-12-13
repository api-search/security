---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leaderra-ai-credits-api-openapi.yml
  format: yaml
  label: Leaderra Credits API
  slug: leaderra-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaderra-ai/openapi/leaderra-ai-credits-api-openapi.yml
- filename: leaderra-ai-reveal-api-openapi.yml
  format: yaml
  label: Leaderra Reveal API
  slug: leaderra-ai-reveal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaderra-ai/openapi/leaderra-ai-reveal-api-openapi.yml
- filename: leaderra-ai-search-api-openapi.yml
  format: yaml
  label: Leaderra Search API
  slug: leaderra-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaderra-ai/openapi/leaderra-ai-search-api-openapi.yml
- filename: leaderra-ai-signals-api-openapi.yml
  format: yaml
  label: Leaderra Signals API
  slug: leaderra-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaderra-ai/openapi/leaderra-ai-signals-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Leaderra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leaderra secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Leaderra
provider_slug: leaderra-ai
scheme_count: 1
schemes:
- description: 'API key as Bearer token — free key at https://leaderra.ai/signup (format: ldr_live_...)'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/leaderra-ai-openapi.yml
  type: http
slug: leaderra-ai-authentication
source_filename: leaderra-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: derived\nsource: openapi/leaderra-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key as Bearer token — free key at https://leaderra.ai/signup (format: ldr_live_...)'\n  sources:\n  - openapi/leaderra-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/leaderra-ai/authentication/leaderra-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Sales
- Appointment-Setting
- Lead Generation
- B2B
---
