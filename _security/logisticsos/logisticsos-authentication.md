---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: logisticsos-clustering-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Clustering APIs API
  slug: logisticsos-clustering-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-clustering-apis-api-openapi.yml
- filename: logisticsos-optimization-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Optimization APIs API
  slug: logisticsos-optimization-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-optimization-apis-api-openapi.yml
- filename: logisticsos-route-optimization-api-openapi.yml
  format: yaml
  label: LogisticsOS route optimization API
  slug: logisticsos-route-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-route-optimization-api-openapi.yml
- filename: logisticsos-routing-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Routing APIs API
  slug: logisticsos-routing-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-routing-apis-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: LogisticsOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: LogisticsOS secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: LogisticsOS
provider_slug: logisticsos
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/logisticsos-openapi.yml
  - openapi/logisticsos-v2-openapi.yml
  type: apiKey
slug: logisticsos-authentication
source_filename: logisticsos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/logisticsos-openapi.yml, openapi/logisticsos-v2-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/logisticsos-openapi.yml\n  - openapi/logisticsos-v2-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/logisticsos/authentication/logisticsos-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Route Optimization
- Logistics
- Last-Mile Delivery
- Fleet Management
- Delivery Planning
- Vehicle Routing
---
