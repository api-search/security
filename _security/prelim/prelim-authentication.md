---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: prelim-application-files-api-openapi.yml
  format: yaml
  label: Prelim Application Files API
  slug: prelim-application-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-application-files-api-openapi.yml
- filename: prelim-applications-api-openapi.yml
  format: yaml
  label: Prelim Applications API
  slug: prelim-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-applications-api-openapi.yml
- filename: prelim-forms-api-openapi.yml
  format: yaml
  label: Prelim Forms API
  slug: prelim-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-forms-api-openapi.yml
- filename: prelim-internal-users-api-openapi.yml
  format: yaml
  label: Prelim Internal Users API
  slug: prelim-internal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-internal-users-api-openapi.yml
- filename: prelim-policies-api-openapi.yml
  format: yaml
  label: Prelim Policies API
  slug: prelim-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-policies-api-openapi.yml
- filename: prelim-roles-api-openapi.yml
  format: yaml
  label: Prelim Roles API
  slug: prelim-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-roles-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prelim Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prelim secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Prelim
provider_slug: prelim
scheme_count: 2
schemes:
- description: 'The reference documents every operation with an Authorization header defaulting to "Bearer {token}". Tokens are issued manually: "To get started, ask your account administrator to send a ticket requesting a Bearer token."'
  in: header
  name: bearer
  obtain: Account administrator files a support ticket requesting a Bearer token (no self-serve key issuance documented).
  parameter: Authorization
  scheme: bearer
  sources:
  - https://docs.prelim.com/reference/getting-started-with-your-api-1
  - https://docs.prelim.com/reference/list-applications
  type: http
- in: query
  name: sec0
  note: Declared in the ReadMe-embedded OpenAPI securitySchemes; the prose docs describe only Bearer tokens.
  parameter: api_key
  sources:
  - openapi/prelim-api-openapi.yml
  type: apiKey
slug: prelim-authentication
source_filename: prelim-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.prelim.com/reference/getting-started-with-your-api-1\ndocs: https://docs.prelim.com/reference/getting-started-with-your-api-1\nsummary:\n  types:\n  - http\n  - apiKey\n  primary: Bearer token in the Authorization header\n  api_key_in:\n  - query\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  parameter: Authorization\n  description: 'The reference documents every operation with an Authorization header defaulting to \"Bearer {token}\".\n    Tokens are issued manually: \"To get started, ask your account administrator to send a ticket requesting a Bearer\n    token.\"'\n  obtain: Account administrator files a support ticket requesting a Bearer token (no self-serve key issuance documented).\n  sources:\n  - https://docs.prelim.com/reference/getting-started-with-your-api-1\n  - https://docs.prelim.com/reference/list-applications\n- name: sec0\n  type: apiKey\n  in: query\n  parameter: api_key\n\
  \  note: Declared in the ReadMe-embedded OpenAPI securitySchemes; the prose docs describe only Bearer tokens.\n  sources:\n  - openapi/prelim-api-openapi.yml\nenvironment_keys:\n  note: Deployment Connections between a sandbox and a production Prelim environment use per-environment Source/Target\n    API keys copied from the Admin page.\n  source: https://docs.prelim.com/docs/deployment-connections\n"
source_yaml_url: https://artifacts.apis.io/prelim/authentication/prelim-authentication.yml
summary_line: http/apiKey · 2 schemes
tags:
- Company
- Banking
- Account Opening
- Customer Onboarding
- Financial Services
- Fintech
- Loan Origination
---
