---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: solum-health-monitoring-api-openapi.yml
  format: yaml
  label: Solum Health Monitoring API
  slug: solum-health-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-monitoring-api-openapi.yml
- filename: solum-health-patient-external-ids-api-openapi.yml
  format: yaml
  label: Solum Health Patient External IDs API
  slug: solum-health-patient-external-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patient-external-ids-api-openapi.yml
- filename: solum-health-patient-policies-api-openapi.yml
  format: yaml
  label: Solum Health Patient Policies API
  slug: solum-health-patient-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patient-policies-api-openapi.yml
- filename: solum-health-patients-api-openapi.yml
  format: yaml
  label: Solum Health Patients API
  slug: solum-health-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-patients-api-openapi.yml
- filename: solum-health-specialties-api-openapi.yml
  format: yaml
  label: Solum Health Specialties API
  slug: solum-health-specialties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-specialties-api-openapi.yml
- filename: solum-health-verification-of-benefits-api-openapi.yml
  format: yaml
  label: Solum Health Verification of Benefits API
  slug: solum-health-verification-of-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solum-health/openapi/solum-health-verification-of-benefits-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Solum Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Solum Health secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Solum Health
provider_slug: solum-health
scheme_count: 2
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/solum-health-openapi.yml
  type: apiKey
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/solum-health-openapi.yml
  type: http
slug: solum-health-authentication
source_filename: solum-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/solum-health-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/solum-health-openapi.yml\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/solum-health-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/solum-health/authentication/solum-health-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Healthcare
- Insurance Verification
- Eligibility
- Prior Authorization
- Revenue Cycle Management
- Patients
- Artificial Intelligence
- Webhook
---
