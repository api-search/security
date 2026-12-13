---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paychex-developer-companies-api-openapi.yml
  format: yaml
  label: Paychex Companies API
  slug: paychex-developer-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-companies-api-openapi.yml
- filename: paychex-developer-time-entries-api-openapi.yml
  format: yaml
  label: Paychex Time Entries API
  slug: paychex-developer-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-time-entries-api-openapi.yml
- filename: paychex-developer-workers-api-openapi.yml
  format: yaml
  label: Paychex Workers API
  slug: paychex-developer-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-workers-api-openapi.yml
- filename: paychex-developer-authentication-api-openapi.yml
  format: yaml
  label: Paychex Authentication API
  slug: paychex-developer-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-authentication-api-openapi.yml
- filename: paychex-developer-company-api-openapi.yml
  format: yaml
  label: Paychex Company API
  slug: paychex-developer-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-company-api-openapi.yml
- filename: paychex-developer-management-api-openapi.yml
  format: yaml
  label: Paychex Management API
  slug: paychex-developer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-management-api-openapi.yml
- filename: paychex-developer-payroll-api-openapi.yml
  format: yaml
  label: Paychex Payroll API
  slug: paychex-developer-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-payroll-api-openapi.yml
- filename: paychex-developer-webhooks-api-openapi.yml
  format: yaml
  label: Paychex Webhooks API
  slug: paychex-developer-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-webhooks-api-openapi.yml
- filename: paychex-developer-worker-api-openapi.yml
  format: yaml
  label: Paychex Worker API
  slug: paychex-developer-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-worker-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Paychex Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Paychex secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Paychex
provider_slug: paychex-developer
scheme_count: 1
schemes:
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.paychex.com/auth/oauth/v2/token
  name: oauth2ClientCredentials
  sources:
  - openapi/paychex-payroll-companies-openapi.yml
  - openapi/paychex-time-openapi.yml
  - openapi/paychex-workers-openapi.yml
  type: oauth2
slug: paychex-developer-authentication
source_filename: paychex-developer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/paychex-payroll-companies-openapi.yml, openapi/paychex-time-openapi.yml, openapi/paychex-workers-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2ClientCredentials\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.paychex.com/auth/oauth/v2/token\n    scopes: 0\n  sources:\n  - openapi/paychex-payroll-companies-openapi.yml\n  - openapi/paychex-time-openapi.yml\n  - openapi/paychex-workers-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/paychex-developer/authentication/paychex-developer-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Benefits
- HCM
- Human Resources
- Paychex Flex
- Payroll
- Time and Attendance
- Workforce
- Fortune 1000
- Employee Benefits
---
