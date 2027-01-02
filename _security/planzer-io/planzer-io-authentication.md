---
anonymous_access: false
api_key_in: []
api_specs:
- filename: planzer-io-account-api-openapi.yml
  format: yaml
  label: Planzer.io Account API
  slug: planzer-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-account-api-openapi.yml
- filename: planzer-io-projects-and-tags-api-openapi.yml
  format: yaml
  label: Planzer.io Projects and tags API
  slug: planzer-io-projects-and-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-projects-and-tags-api-openapi.yml
- filename: planzer-io-tasks-api-openapi.yml
  format: yaml
  label: Planzer.io Tasks API
  slug: planzer-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-tasks-api-openapi.yml
- filename: planzer-io-webhooks-api-openapi.yml
  format: yaml
  label: Planzer.io Webhooks API
  slug: planzer-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Planzer.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Planzer.io secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Planzer.io
provider_slug: planzer-io
scheme_count: 1
schemes:
- bearerFormat: pk_…
  description: A personal API key from Settings → Integrations → API keys.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/planzer-io-openapi.yml
  type: http
slug: planzer-io-authentication
source_filename: planzer-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/planzer-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: pk_…\n  description: A personal API key from Settings → Integrations → API keys.\n  sources:\n  - openapi/planzer-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/planzer-io/authentication/planzer-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Productivity
- Planner
- Calendar
- Time Blocking
---
