---
anonymous_access: false
api_key_in: []
api_specs:
- filename: carbonai-commercial-rent-rolls-api-openapi.yml
  format: yaml
  label: CarbonAI Commercial Rent Rolls API
  slug: carbonai-commercial-rent-rolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-commercial-rent-rolls-api-openapi.yml
- filename: carbonai-deals-api-openapi.yml
  format: yaml
  label: CarbonAI Deals API
  slug: carbonai-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-deals-api-openapi.yml
- filename: carbonai-leases-api-openapi.yml
  format: yaml
  label: CarbonAI Leases API
  slug: carbonai-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-leases-api-openapi.yml
- filename: carbonai-loan-agreements-api-openapi.yml
  format: yaml
  label: CarbonAI Loan Agreements API
  slug: carbonai-loan-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-loan-agreements-api-openapi.yml
- filename: carbonai-multi-family-rent-rolls-api-openapi.yml
  format: yaml
  label: CarbonAI Multi-Family Rent Rolls API
  slug: carbonai-multi-family-rent-rolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-multi-family-rent-rolls-api-openapi.yml
- filename: carbonai-operating-statements-api-openapi.yml
  format: yaml
  label: CarbonAI Operating Statements API
  slug: carbonai-operating-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-operating-statements-api-openapi.yml
- filename: carbonai-usage-api-openapi.yml
  format: yaml
  label: CarbonAI Usage API
  slug: carbonai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-usage-api-openapi.yml
- filename: carbonai-workspaces-api-openapi.yml
  format: yaml
  label: CarbonAI Workspaces API
  slug: carbonai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CarbonAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: CarbonAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CarbonAI
provider_slug: carbonai
scheme_count: 1
schemes:
- bearerFormat: API_KEY
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/carbonai-openapi.json
  type: http
slug: carbonai-authentication
source_filename: carbonai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: derived\nsource: openapi/carbonai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API_KEY\n  sources:\n  - openapi/carbonai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/carbonai/authentication/carbonai-authentication.yml
summary_line: http · 1 scheme
tags:
- CRE Finance
- Underwriting
- Due Diligence
- Asset Surveillance
- AI Agents
- Lending Workflow
- Security
---
