---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pebl-benefits-api-openapi.yml
  format: yaml
  label: Pebl Benefits API
  slug: pebl-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-benefits-api-openapi.yml
- filename: pebl-compensation-api-openapi.yml
  format: yaml
  label: Pebl Compensation API
  slug: pebl-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-compensation-api-openapi.yml
- filename: pebl-employee-profile-api-openapi.yml
  format: yaml
  label: Pebl Employee Profile API
  slug: pebl-employee-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-employee-profile-api-openapi.yml
- filename: pebl-health-check-api-openapi.yml
  format: yaml
  label: Pebl Health Check API
  slug: pebl-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-health-check-api-openapi.yml
- filename: pebl-lead-generation-api-openapi.yml
  format: yaml
  label: Pebl Lead Generation API
  slug: pebl-lead-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-lead-generation-api-openapi.yml
- filename: pebl-offboarding-api-openapi.yml
  format: yaml
  label: Pebl Offboarding API
  slug: pebl-offboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-offboarding-api-openapi.yml
- filename: pebl-offer-generation-api-openapi.yml
  format: yaml
  label: Pebl Offer Generation API
  slug: pebl-offer-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-offer-generation-api-openapi.yml
- filename: pebl-options-api-openapi.yml
  format: yaml
  label: Pebl Options API
  slug: pebl-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-options-api-openapi.yml
- filename: pebl-quote-generation-api-openapi.yml
  format: yaml
  label: Pebl Quote Generation API
  slug: pebl-quote-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-quote-generation-api-openapi.yml
- filename: pebl-time-off-api-openapi.yml
  format: yaml
  label: Pebl Time Off API
  slug: pebl-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-time-off-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Pebl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pebl secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pebl
provider_slug: pebl
scheme_count: 3
schemes:
- description: Your user-owned Pebl API key (starts with `pebl_`), sent in the `X-Api-Key` header on every request. A company admin creates it in the Pebl platform at `/iam/apikeys`. Sandbox and production keys are separate. See https://developer.hellopebl.com/getting-started/api-key
  in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/pebl-openapi.yml
  type: apiKey
- description: Network access pass issued by Pebl, sent in the `X-Pebl-Pass` header together with `X-Api-Key`. Required unless Pebl has allowlisted the public IP addresses your requests come from. The value is different for each environment. See https://developer.hellopebl.com/getting-started/authentication
  in: header
  name: PeblPass
  parameter: X-Pebl-Pass
  sources:
  - openapi/pebl-openapi.yml
  type: apiKey
- in: header
  name: Public
  parameter: X-Public
  sources:
  - openapi/pebl-openapi.yml
  type: apiKey
slug: pebl-authentication
source_filename: pebl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/pebl-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your user-owned Pebl API key (starts with `pebl_`), sent in the `X-Api-Key` header\n    on every request. A company admin creates it in the Pebl platform at `/iam/apikeys`. Sandbox\n    and production keys are separate. See https://developer.hellopebl.com/getting-started/api-key\n  sources:\n  - openapi/pebl-openapi.yml\n- name: PeblPass\n  type: apiKey\n  in: header\n  parameter: X-Pebl-Pass\n  description: Network access pass issued by Pebl, sent in the `X-Pebl-Pass` header together\n    with `X-Api-Key`. Required unless Pebl has allowlisted the public IP addresses your requests\n    come from. The value is different for each environment. See https://developer.hellopebl.com/getting-started/authentication\n  sources:\n  - openapi/pebl-openapi.yml\n\
  - name: Public\n  type: apiKey\n  in: header\n  parameter: X-Public\n  sources:\n  - openapi/pebl-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pebl/authentication/pebl-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Human Resources
- Payroll
- Global Workforce
- Employer of Record
- Artificial Intelligence
---
