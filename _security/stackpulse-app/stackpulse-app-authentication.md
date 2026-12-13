---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stackpulse-app-dashboards-api-openapi.yml
  format: yaml
  label: Stackpulse Dashboards API
  slug: stackpulse-app-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-dashboards-api-openapi.yml
- filename: stackpulse-app-me-api-openapi.yml
  format: yaml
  label: Stackpulse Me API
  slug: stackpulse-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-me-api-openapi.yml
- filename: stackpulse-app-monitors-api-openapi.yml
  format: yaml
  label: Stackpulse Monitors API
  slug: stackpulse-app-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-monitors-api-openapi.yml
- filename: stackpulse-app-outages-api-openapi.yml
  format: yaml
  label: Stackpulse Outages API
  slug: stackpulse-app-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-outages-api-openapi.yml
- filename: stackpulse-app-services-api-openapi.yml
  format: yaml
  label: Stackpulse Services API
  slug: stackpulse-app-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-services-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stackpulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stackpulse secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stackpulse
provider_slug: stackpulse-app
scheme_count: 1
schemes:
- name: apiKey
  scheme: bearer
  sources:
  - openapi/stackpulse-app-openapi.yml
  type: http
slug: stackpulse-app-authentication
source_filename: stackpulse-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/stackpulse-app-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/stackpulse-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stackpulse-app/authentication/stackpulse-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Status Monitoring
- Software-as-a-Service
- Dashboards
- Uptime
- Incident Management
---
