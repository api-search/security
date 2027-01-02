---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: office-ally-claim-status-api-openapi.yml
  format: yaml
  label: Office Ally Claim Status API
  slug: office-ally-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-claim-status-api-openapi.yml
- filename: office-ally-dental-claims-api-openapi.yml
  format: yaml
  label: Office Ally Dental Claims API
  slug: office-ally-dental-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-dental-claims-api-openapi.yml
- filename: office-ally-eligibility-benefits-api-openapi.yml
  format: yaml
  label: Office Ally Eligibility & Benefits API
  slug: office-ally-eligibility-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-eligibility-benefits-api-openapi.yml
- filename: office-ally-institutional-claims-api-openapi.yml
  format: yaml
  label: Office Ally Institutional Claims API
  slug: office-ally-institutional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-institutional-claims-api-openapi.yml
- filename: office-ally-professional-claims-api-openapi.yml
  format: yaml
  label: Office Ally Professional Claims API
  slug: office-ally-professional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-professional-claims-api-openapi.yml
- filename: office-ally-realtime-api-openapi.yml
  format: yaml
  label: Office Ally Real Time API
  slug: office-ally-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-realtime-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Office Ally Authentication
name_suffix: Authentication
oauth_flows: []
overview: Office Ally secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Office Ally
provider_slug: office-ally
scheme_count: 1
schemes:
- description: Your API key. The Authorization header is also accepted.
  in: header
  name: apiKey
  parameter: api-key
  sources:
  - openapi/office-ally-edi-openapi.yml
  type: apiKey
slug: office-ally-authentication
source_filename: office-ally-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/office-ally-edi-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: api-key\n  description: Your API key. The Authorization header is also accepted.\n  sources:\n  - openapi/office-ally-edi-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/office-ally/authentication/office-ally-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Healthcare
- EDI
- Clearinghouse
- Revenue Cycle Management
- Insurance Eligibility
- Medical Claims
- X12
- HIPAA
---
