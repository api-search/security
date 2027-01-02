---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: salarybox-attendance-api-openapi.yml
  format: yaml
  label: SalaryBox Attendance API
  slug: salarybox-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-attendance-api-openapi.yml
- filename: salarybox-billing-api-openapi.yml
  format: yaml
  label: SalaryBox Billing API
  slug: salarybox-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-billing-api-openapi.yml
- filename: salarybox-company-api-openapi.yml
  format: yaml
  label: SalaryBox Company API
  slug: salarybox-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-company-api-openapi.yml
- filename: salarybox-crm-api-openapi.yml
  format: yaml
  label: SalaryBox CRM API
  slug: salarybox-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-crm-api-openapi.yml
- filename: salarybox-leave-api-openapi.yml
  format: yaml
  label: SalaryBox Leave API
  slug: salarybox-leave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-leave-api-openapi.yml
- filename: salarybox-location-api-openapi.yml
  format: yaml
  label: SalaryBox Location API
  slug: salarybox-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-location-api-openapi.yml
- filename: salarybox-payroll-api-openapi.yml
  format: yaml
  label: SalaryBox Payroll API
  slug: salarybox-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-payroll-api-openapi.yml
- filename: salarybox-staff-api-openapi.yml
  format: yaml
  label: SalaryBox Staff API
  slug: salarybox-staff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-staff-api-openapi.yml
- filename: salarybox-staffverification-api-openapi.yml
  format: yaml
  label: SalaryBox Staff Verification API
  slug: salarybox-staffverification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-staffverification-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SalaryBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: SalaryBox secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SalaryBox
provider_slug: salarybox
scheme_count: 1
schemes:
- description: 'Format: "Api-Key {api-key}"'
  format: 'Authorization: Api-Key {api-key}'
  in: header
  key_management: https://web.salarybox.in/api-key-management
  name: ApiKeyAuth
  note: Keep keys on your server; never put one in a browser or mobile app. An active SalaryBox subscription is required (403 otherwise).
  parameter: Authorization
  principal: A key acts as the Admin who created it; if that Admin is made inactive or removed, every call returns 401 "Invalid Api-Key".
  sources:
  - openapi/salarybox-openapi.yml
  type: apiKey
slug: salarybox-authentication
source_filename: salarybox-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.salarybox.in/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Format: \"Api-Key {api-key}\"'\n  sources:\n  - openapi/salarybox-openapi.yml\n  format: 'Authorization: Api-Key {api-key}'\n  key_management: https://web.salarybox.in/api-key-management\n  principal: A key acts as the Admin who created it; if that Admin is made inactive or removed, every call returns\n    401 \"Invalid Api-Key\".\n  note: Keep keys on your server; never put one in a browser or mobile app. An active SalaryBox subscription is\n    required (403 otherwise).\ndocs: https://docs.salarybox.in/authentication\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/salarybox/authentication/salarybox-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Payroll
- Attendance
- Human Resources
- Workforce Management
- India
- Leave Management
---
