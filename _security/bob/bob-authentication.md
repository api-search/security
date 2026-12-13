---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bob-attendance-api-openapi.yml
  format: yaml
  label: HiBob Attendance API
  slug: bob-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-attendance-api-openapi.yml
- filename: bob-documents-api-openapi.yml
  format: yaml
  label: HiBob Documents API
  slug: bob-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-documents-api-openapi.yml
- filename: bob-employee-tables-api-openapi.yml
  format: yaml
  label: HiBob Employee Tables API
  slug: bob-employee-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-employee-tables-api-openapi.yml
- filename: bob-goals-api-openapi.yml
  format: yaml
  label: HiBob Goals API
  slug: bob-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-goals-api-openapi.yml
- filename: bob-hiring-api-openapi.yml
  format: yaml
  label: HiBob Hiring API
  slug: bob-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-hiring-api-openapi.yml
- filename: bob-learning-api-openapi.yml
  format: yaml
  label: HiBob Learning API
  slug: bob-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-learning-api-openapi.yml
- filename: bob-people-api-openapi.yml
  format: yaml
  label: HiBob People API
  slug: bob-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-people-api-openapi.yml
- filename: bob-projects-api-openapi.yml
  format: yaml
  label: HiBob Projects API
  slug: bob-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-projects-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: HiBob Authentication
name_suffix: Authentication
oauth_flows: []
overview: HiBob secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: HiBob
provider_slug: bob
scheme_count: 1
schemes:
- description: Service user credentials passed via HTTP Basic Authorization header
  name: serviceUserAuth
  scheme: basic
  sources:
  - openapi/bob-attendance-api-openapi.yml
  - openapi/bob-documents-api-openapi.yml
  - openapi/bob-employee-tables-api-openapi.yml
  - openapi/bob-goals-api-openapi.yml
  - openapi/bob-hiring-api-openapi.yml
  - openapi/bob-learning-api-openapi.yml
  - openapi/bob-people-api-openapi.yml
  - openapi/bob-projects-api-openapi.yml
  type: http
slug: bob-authentication
source_filename: bob-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/bob-attendance-api-openapi.yml, openapi/bob-documents-api-openapi.yml, openapi/bob-employee-tables-api-openapi.yml,\n  openapi/bob-goals-api-openapi.yml, openapi/bob-hiring-api-openapi.yml, openapi/bob-learning-api-openapi.yml,\n  openapi/bob-people-api-openapi.yml, openapi/bob-projects-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: serviceUserAuth\n  type: http\n  scheme: basic\n  description: Service user credentials passed via HTTP Basic Authorization header\n  sources:\n  - openapi/bob-attendance-api-openapi.yml\n  - openapi/bob-documents-api-openapi.yml\n  - openapi/bob-employee-tables-api-openapi.yml\n  - openapi/bob-goals-api-openapi.yml\n  - openapi/bob-hiring-api-openapi.yml\n  - openapi/bob-learning-api-openapi.yml\n  - openapi/bob-people-api-openapi.yml\n  - openapi/bob-projects-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bob/authentication/bob-authentication.yml
summary_line: http · 1 scheme
tags:
- Human Resources
- HRIS
- Employee Management
- Time Off
- Attendance
- Payroll
- Workforce Planning
- Onboarding
- Goals
- OKRs
---
