---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: turno-assignments-api-openapi.yml
  format: yaml
  label: Turno Assignments API
  slug: turno-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-assignments-api-openapi.yml
- filename: turno-blocked-dates-api-openapi.yml
  format: yaml
  label: Turno Blocked Dates API
  slug: turno-blocked-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-blocked-dates-api-openapi.yml
- filename: turno-bookings-api-openapi.yml
  format: yaml
  label: Turno Bookings API
  slug: turno-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-bookings-api-openapi.yml
- filename: turno-checklists-api-openapi.yml
  format: yaml
  label: Turno Checklists API
  slug: turno-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-checklists-api-openapi.yml
- filename: turno-cleaners-api-openapi.yml
  format: yaml
  label: Turno Cleaners API
  slug: turno-cleaners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-cleaners-api-openapi.yml
- filename: turno-ext-1-0-api-openapi.yml
  format: yaml
  label: Turno Ext.1.0 API
  slug: turno-ext-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-ext-1-0-api-openapi.yml
- filename: turno-oauth-api-openapi.yml
  format: yaml
  label: Turno OAuth API
  slug: turno-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-oauth-api-openapi.yml
- filename: turno-problems-api-openapi.yml
  format: yaml
  label: Turno Problems API
  slug: turno-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-problems-api-openapi.yml
- filename: turno-projects-api-openapi.yml
  format: yaml
  label: Turno Projects API
  slug: turno-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-projects-api-openapi.yml
- filename: turno-properties-api-openapi.yml
  format: yaml
  label: Turno Properties API
  slug: turno-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-properties-api-openapi.yml
- filename: turno-reviews-api-openapi.yml
  format: yaml
  label: Turno Reviews API
  slug: turno-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-reviews-api-openapi.yml
- filename: turno-webhooks-api-openapi.yml
  format: yaml
  label: Turno Webhooks API
  slug: turno-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Turno Authentication
name_suffix: Authentication
oauth_flows: []
overview: Turno secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Turno
provider_slug: turno
scheme_count: 2
schemes:
- description: Bearer access token issued to approved partners via OAuth flow.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/turno-openapi.yml
  - openapi/turno-v1-openapi.yml
  type: http
- description: Partner identifier passed alongside the bearer token.
  in: header
  name: partnerIdHeader
  parameter: TBNB-Partner-ID
  sources:
  - openapi/turno-openapi.yml
  - openapi/turno-v1-openapi.yml
  type: apiKey
slug: turno-authentication
source_filename: turno-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: derived\nsource: openapi/turno-openapi.yml, openapi/turno-v1-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Bearer access token issued to approved partners via OAuth flow.\n  sources:\n  - openapi/turno-openapi.yml\n  - openapi/turno-v1-openapi.yml\n- name: partnerIdHeader\n  type: apiKey\n  in: header\n  parameter: TBNB-Partner-ID\n  description: Partner identifier passed alongside the bearer token.\n  sources:\n  - openapi/turno-openapi.yml\n  - openapi/turno-v1-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/turno/authentication/turno-authentication.yml
summary_line: apiKey/http · header partnerIdHeader · 2 schemes
tags:
- Company
- Short-Term Rental
- Vacation Rentals
- Cleaning
- Turnover Management
- Property Management
- Airbnb
---
