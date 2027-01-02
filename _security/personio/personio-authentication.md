---
anonymous_access: false
api_key_in: []
api_specs:
- filename: personio-absence-periods-api-openapi.yml
  format: yaml
  label: Personio Absence Periods API
  slug: personio-absence-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absence-periods-api-openapi.yml
- filename: personio-auth-api-openapi.yml
  format: yaml
  label: Personio Auth API
  slug: personio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-auth-api-openapi.yml
- filename: personio-persons-api-openapi.yml
  format: yaml
  label: Personio Persons API
  slug: personio-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-persons-api-openapi.yml
- filename: personio-projects-api-openapi.yml
  format: yaml
  label: Personio Projects API
  slug: personio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-projects-api-openapi.yml
- filename: personio-webhooks-api-openapi.yml
  format: yaml
  label: Personio Webhooks API
  slug: personio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-webhooks-api-openapi.yml
- filename: personio-absences-api-openapi.yml
  format: yaml
  label: Personio Absences API
  slug: personio-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absences-api-openapi.yml
- filename: personio-application-api-openapi.yml
  format: yaml
  label: Personio Application API
  slug: personio-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-application-api-openapi.yml
- filename: personio-application-documents-api-openapi.yml
  format: yaml
  label: Personio Application Documents API
  slug: personio-application-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-application-documents-api-openapi.yml
- filename: personio-attendances-api-openapi.yml
  format: yaml
  label: Personio Attendances API
  slug: personio-attendances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-attendances-api-openapi.yml
- filename: personio-custom-reports-api-openapi.yml
  format: yaml
  label: Personio Custom Reports API
  slug: personio-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-custom-reports-api-openapi.yml
- filename: personio-deprecated-applicant-api-openapi.yml
  format: yaml
  label: Personio [DEPRECATED] Applicant API
  slug: personio-deprecated-applicant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-deprecated-applicant-api-openapi.yml
- filename: personio-documents-api-openapi.yml
  format: yaml
  label: Personio Documents API
  slug: personio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-documents-api-openapi.yml
- filename: personio-employees-api-openapi.yml
  format: yaml
  label: Personio Employees API
  slug: personio-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-employees-api-openapi.yml
- filename: personio-xml-api-openapi.yml
  format: yaml
  label: Personio XML API
  slug: personio-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-xml-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Personio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Personio secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Personio
provider_slug: personio
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Bearer access token obtained from POST /v2/auth/token using the

    OAuth 2.0 Client Credentials grant.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/personio-openapi.yml
  type: http
slug: personio-authentication
source_filename: personio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/personio-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: |-\n    Bearer access token obtained from POST /v2/auth/token using the\n    OAuth 2.0 Client Credentials grant.\n  sources:\n  - openapi/personio-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/personio/authentication/personio-authentication.yml
summary_line: http · 1 scheme
tags:
- Human Resources
- HRIS
- Recruiting
- Applicant Tracking
- Absence Management
- Time Tracking
- Europe HR
---
