---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perfdelta-account-api-openapi.yml
  format: yaml
  label: PerfDelta Account API
  slug: perfdelta-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-account-api-openapi.yml
- filename: perfdelta-budgets-api-openapi.yml
  format: yaml
  label: PerfDelta Budgets API
  slug: perfdelta-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-budgets-api-openapi.yml
- filename: perfdelta-notes-api-openapi.yml
  format: yaml
  label: PerfDelta Notes API
  slug: perfdelta-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-notes-api-openapi.yml
- filename: perfdelta-projects-api-openapi.yml
  format: yaml
  label: PerfDelta Projects API
  slug: perfdelta-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-projects-api-openapi.yml
- filename: perfdelta-reports-api-openapi.yml
  format: yaml
  label: PerfDelta Reports API
  slug: perfdelta-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-reports-api-openapi.yml
- filename: perfdelta-scans-api-openapi.yml
  format: yaml
  label: PerfDelta Scans API
  slug: perfdelta-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfdelta/openapi/perfdelta-scans-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PerfDelta Authentication
name_suffix: Authentication
oauth_flows: []
overview: PerfDelta secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PerfDelta
provider_slug: perfdelta
scheme_count: 1
schemes:
- description: PerfDelta API key, e.g. pdk_live_...
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/perfdelta-openapi.json
  type: http
slug: perfdelta-authentication
source_filename: perfdelta-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/perfdelta-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: PerfDelta API key, e.g. pdk_live_...\n  sources:\n  - openapi/perfdelta-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/perfdelta/authentication/perfdelta-authentication.yml
summary_line: http · 1 scheme
tags:
- Performance
- Web Vitals
- Page Speed
- Monitoring
---
