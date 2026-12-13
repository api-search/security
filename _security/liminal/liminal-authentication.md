---
anonymous_access: false
api_key_in: []
api_specs:
- filename: liminal-history-api-openapi.yml
  format: yaml
  label: Liminal History API
  slug: liminal-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-history-api-openapi.yml
- filename: liminal-probe-config-api-openapi.yml
  format: yaml
  label: Liminal Probe Config API
  slug: liminal-probe-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-probe-config-api-openapi.yml
- filename: liminal-service-levels-api-openapi.yml
  format: yaml
  label: Liminal Service Levels API
  slug: liminal-service-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-service-levels-api-openapi.yml
- filename: liminal-services-api-openapi.yml
  format: yaml
  label: Liminal Services API
  slug: liminal-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-services-api-openapi.yml
- filename: liminal-thresholds-api-openapi.yml
  format: yaml
  label: Liminal Thresholds API
  slug: liminal-thresholds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-thresholds-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Liminal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Liminal secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Liminal
provider_slug: liminal
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/liminal-status-openapi.json
  type: http
slug: liminal-authentication
source_filename: liminal-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/liminal-status-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/liminal-status-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/liminal/authentication/liminal-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Intelligence
- Data
- Analytics
- Fraud Prevention
---
