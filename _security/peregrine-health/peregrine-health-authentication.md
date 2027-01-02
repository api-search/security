---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peregrine-health-aircall-api-openapi.yml
  format: yaml
  label: Peregrine Health Aircall API
  slug: peregrine-health-aircall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-aircall-api-openapi.yml
- filename: peregrine-health-health-api-openapi.yml
  format: yaml
  label: Peregrine Health Health API
  slug: peregrine-health-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-health-api-openapi.yml
- filename: peregrine-health-mcp-api-openapi.yml
  format: yaml
  label: Peregrine Health MCP API
  slug: peregrine-health-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-mcp-api-openapi.yml
- filename: peregrine-health-metrics-api-openapi.yml
  format: yaml
  label: Peregrine Health Metrics API
  slug: peregrine-health-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-metrics-api-openapi.yml
- filename: peregrine-health-peregrine-partner-operations-api-api-openapi.yml
  format: yaml
  label: Peregrine Health Peregrine Partner Operations API
  slug: peregrine-health-peregrine-partner-operations-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-peregrine-partner-operations-api-api-openapi.yml
- filename: peregrine-health-peregrine-scheduling-api-api-openapi.yml
  format: yaml
  label: Peregrine Health Peregrine Scheduling API
  slug: peregrine-health-peregrine-scheduling-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-peregrine-scheduling-api-api-openapi.yml
- filename: peregrine-health-webhooks-api-openapi.yml
  format: yaml
  label: Peregrine Health Webhooks API
  slug: peregrine-health-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peregrine-health/openapi/peregrine-health-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Peregrine Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peregrine Health secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Peregrine Health
provider_slug: peregrine-health
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/peregrinehealth-partner-openapi.json
  - openapi/peregrinehealth-scheduling-openapi.json
  type: http
slug: peregrine-health-authentication
source_filename: peregrine-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/peregrinehealth-partner-openapi.json, openapi/peregrinehealth-scheduling-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/peregrinehealth-partner-openapi.json\n  - openapi/peregrinehealth-scheduling-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/peregrine-health/authentication/peregrine-health-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Healthcare
- Behavioral Health
- Community Health
---
