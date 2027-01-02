---
anonymous_access: false
api_key_in: []
api_specs:
- filename: risecal-io-calendars-api-openapi.yml
  format: yaml
  label: RiseCal Calendars API
  slug: risecal-io-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-calendars-api-openapi.yml
- filename: risecal-io-events-api-openapi.yml
  format: yaml
  label: RiseCal Events API
  slug: risecal-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-events-api-openapi.yml
- filename: risecal-io-public-api-openapi.yml
  format: yaml
  label: RiseCal Public API
  slug: risecal-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-public-api-openapi.yml
- filename: risecal-io-submissions-api-openapi.yml
  format: yaml
  label: RiseCal Submissions API
  slug: risecal-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-submissions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RiseCal Authentication
name_suffix: Authentication
oauth_flows: []
overview: RiseCal secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RiseCal
provider_slug: risecal-io
scheme_count: 1
schemes:
- description: 'API key from Settings → API keys (format: rc_live_…)'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/risecal-io-openapi.json
  type: http
slug: risecal-io-authentication
source_filename: risecal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/risecal-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from Settings → API keys (format: rc_live_…)'\n  sources:\n  - openapi/risecal-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/risecal-io/authentication/risecal-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Calendar
- API
- EventManagement
- Community
- SaaS
---
