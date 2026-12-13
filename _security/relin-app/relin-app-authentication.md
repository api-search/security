---
anonymous_access: false
api_key_in: []
api_specs:
- filename: relin-app-alerts-api-openapi.yml
  format: yaml
  label: Relin Alerts API
  slug: relin-app-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-alerts-api-openapi.yml
- filename: relin-app-api-keys-api-openapi.yml
  format: yaml
  label: Relin API keys API
  slug: relin-app-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-api-keys-api-openapi.yml
- filename: relin-app-dispatch-apps-api-openapi.yml
  format: yaml
  label: Relin Dispatch apps API
  slug: relin-app-dispatch-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-dispatch-apps-api-openapi.yml
- filename: relin-app-endpoints-api-openapi.yml
  format: yaml
  label: Relin Endpoints API
  slug: relin-app-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-endpoints-api-openapi.yml
- filename: relin-app-event-types-api-openapi.yml
  format: yaml
  label: Relin Event types API
  slug: relin-app-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-event-types-api-openapi.yml
- filename: relin-app-events-api-openapi.yml
  format: yaml
  label: Relin Events API
  slug: relin-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-events-api-openapi.yml
- filename: relin-app-messages-api-openapi.yml
  format: yaml
  label: Relin Messages API
  slug: relin-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-messages-api-openapi.yml
- filename: relin-app-metrics-api-openapi.yml
  format: yaml
  label: Relin Metrics API
  slug: relin-app-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-metrics-api-openapi.yml
- filename: relin-app-recipients-api-openapi.yml
  format: yaml
  label: Relin Recipients API
  slug: relin-app-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-recipients-api-openapi.yml
- filename: relin-app-retries-api-openapi.yml
  format: yaml
  label: Relin Retries API
  slug: relin-app-retries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-retries-api-openapi.yml
- filename: relin-app-workspace-api-openapi.yml
  format: yaml
  label: Relin Workspace API
  slug: relin-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relin-app/openapi/relin-app-workspace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Relin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relin secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Relin
provider_slug: relin-app
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/relin-app-openapi.yml
  type: http
slug: relin-app-authentication
source_filename: relin-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/relin-app-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/relin-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/relin-app/authentication/relin-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Webhook
- Reliability
- Monitoring
- Integration
- Alerts
---
