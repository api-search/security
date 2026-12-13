---
anonymous_access: false
api_key_in: []
api_specs:
- filename: loyal-health-analytics-api-openapi.yml
  format: yaml
  label: Loyal Health Analytics API
  slug: loyal-health-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-analytics-api-openapi.yml
- filename: loyal-health-archived-conversations-api-openapi.yml
  format: yaml
  label: Loyal Health Archived Conversations API
  slug: loyal-health-archived-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-archived-conversations-api-openapi.yml
- filename: loyal-health-client-search-api-openapi.yml
  format: yaml
  label: Loyal Health Client  Search API
  slug: loyal-health-client-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-client-search-api-openapi.yml
- filename: loyal-health-comments-api-openapi.yml
  format: yaml
  label: Loyal Health Comments API
  slug: loyal-health-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-comments-api-openapi.yml
- filename: loyal-health-custom-field-definition-api-openapi.yml
  format: yaml
  label: Loyal Health Custom Field Definition API
  slug: loyal-health-custom-field-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-custom-field-definition-api-openapi.yml
- filename: loyal-health-entity-search-api-openapi.yml
  format: yaml
  label: Loyal Health Entity  Search API
  slug: loyal-health-entity-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-entity-search-api-openapi.yml
- filename: loyal-health-form-fills-api-openapi.yml
  format: yaml
  label: Loyal Health Form Fills API
  slug: loyal-health-form-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-form-fills-api-openapi.yml
- filename: loyal-health-location-api-openapi.yml
  format: yaml
  label: Loyal Health Location API
  slug: loyal-health-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-location-api-openapi.yml
- filename: loyal-health-locations-api-openapi.yml
  format: yaml
  label: Loyal Health Locations API
  slug: loyal-health-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-locations-api-openapi.yml
- filename: loyal-health-patient-surveys-api-openapi.yml
  format: yaml
  label: Loyal Health Patient Surveys API
  slug: loyal-health-patient-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-patient-surveys-api-openapi.yml
- filename: loyal-health-provider-api-openapi.yml
  format: yaml
  label: Loyal Health Provider API
  slug: loyal-health-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-provider-api-openapi.yml
- filename: loyal-health-providers-api-openapi.yml
  format: yaml
  label: Loyal Health Providers API
  slug: loyal-health-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-providers-api-openapi.yml
- filename: loyal-health-queues-api-openapi.yml
  format: yaml
  label: Loyal Health Queues API
  slug: loyal-health-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-queues-api-openapi.yml
- filename: loyal-health-rollups-api-openapi.yml
  format: yaml
  label: Loyal Health Rollups API
  slug: loyal-health-rollups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-rollups-api-openapi.yml
- filename: loyal-health-warmup-api-openapi.yml
  format: yaml
  label: Loyal Health Warmup API
  slug: loyal-health-warmup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-warmup-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Loyal Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loyal Health secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Loyal Health
provider_slug: loyal-health
scheme_count: 1
schemes:
- description: Basic Authorization header using the Bearer scheme.
  name: basic
  scheme: basic
  sources:
  - openapi/loyal-health-search-api-openapi.yml
  type: http
slug: loyal-health-authentication
source_filename: loyal-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/loyal-health-search-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: basic\n  type: http\n  scheme: basic\n  description: Basic Authorization header using the Bearer scheme.\n  sources:\n  - openapi/loyal-health-search-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/loyal-health/authentication/loyal-health-authentication.yml
summary_line: http · 1 scheme
tags:
- Healthcare
- Patient Engagement
- Digital Platform
- Data Management
- Scheduling
---
