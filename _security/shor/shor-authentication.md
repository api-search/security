---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shor-attachments-api-openapi.yml
  format: yaml
  label: Shor Attachments API
  slug: shor-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-attachments-api-openapi.yml
- filename: shor-attention-items-api-openapi.yml
  format: yaml
  label: Shor Attention Items API
  slug: shor-attention-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-attention-items-api-openapi.yml
- filename: shor-balances-api-openapi.yml
  format: yaml
  label: Shor Balances API
  slug: shor-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-balances-api-openapi.yml
- filename: shor-business-api-openapi.yml
  format: yaml
  label: Shor Business API
  slug: shor-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-business-api-openapi.yml
- filename: shor-contracts-api-openapi.yml
  format: yaml
  label: Shor Contracts API
  slug: shor-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-contracts-api-openapi.yml
- filename: shor-countries-api-openapi.yml
  format: yaml
  label: Shor Countries API
  slug: shor-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-countries-api-openapi.yml
- filename: shor-country-api-openapi.yml
  format: yaml
  label: Shor Country API
  slug: shor-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-country-api-openapi.yml
- filename: shor-coverage-api-openapi.yml
  format: yaml
  label: Shor Coverage API
  slug: shor-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-coverage-api-openapi.yml
- filename: shor-entities-api-openapi.yml
  format: yaml
  label: Shor Entities API
  slug: shor-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-entities-api-openapi.yml
- filename: shor-estimates-api-openapi.yml
  format: yaml
  label: Shor Estimates API
  slug: shor-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-estimates-api-openapi.yml
- filename: shor-exchange-rate-api-openapi.yml
  format: yaml
  label: Shor Exchange Rate API
  slug: shor-exchange-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-exchange-rate-api-openapi.yml
- filename: shor-milestones-api-openapi.yml
  format: yaml
  label: Shor Milestones API
  slug: shor-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-milestones-api-openapi.yml
- filename: shor-payment-requests-api-openapi.yml
  format: yaml
  label: Shor Payment Requests API
  slug: shor-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-payment-requests-api-openapi.yml
- filename: shor-payments-api-openapi.yml
  format: yaml
  label: Shor Payments API
  slug: shor-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-payments-api-openapi.yml
- filename: shor-search-api-openapi.yml
  format: yaml
  label: Shor Search API
  slug: shor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-search-api-openapi.yml
- filename: shor-talent-api-openapi.yml
  format: yaml
  label: Shor Talent API
  slug: shor-talent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-talent-api-openapi.yml
- filename: shor-tax-forms-api-openapi.yml
  format: yaml
  label: Shor Tax Forms API
  slug: shor-tax-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-tax-forms-api-openapi.yml
- filename: shor-timesheets-api-openapi.yml
  format: yaml
  label: Shor Timesheets API
  slug: shor-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-timesheets-api-openapi.yml
- filename: shor-transactions-api-openapi.yml
  format: yaml
  label: Shor Transactions API
  slug: shor-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-transactions-api-openapi.yml
- filename: shor-upcoming-payments-api-openapi.yml
  format: yaml
  label: Shor Upcoming Payments API
  slug: shor-upcoming-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-upcoming-payments-api-openapi.yml
- filename: shor-workers-api-openapi.yml
  format: yaml
  label: Shor Workers API
  slug: shor-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-workers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shor secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Shor
provider_slug: shor
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/shor-openapi.yml
  type: http
slug: shor-authentication
source_filename: shor-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.shorpay.com/developers/authentication.md\n- https://docs.shorpay.com/developers/mcp.md\n- openapi/shor-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/shor-openapi.yml\ndocs: https://docs.shorpay.com/developers/authentication\napi_keys:\n  created_in: Settings -> MCP & APIs -> API keys (administrators)\n  header: 'Authorization: Bearer $SHOR_API_KEY'\n  lifecycle: expiry, rotation and revocation documented; secret shown once\n  acts_as: the membership that created the key; role changes apply immediately\n  environments: test credentials are accepted only by the matching test environment\n  scopes_ref: scopes/shor-scopes.yml\noauth:\n  surface: hosted MCP server https://mcp.shorpay.com/mcp\n  authorization_server: https://auth.shorpay.com\n  protected_resource_metadata: https://mcp.shorpay.com/.well-known/oauth-protected-resource\n\
  \  scopes_supported:\n  - email\n  - offline_access\n  - openid\n  - profile\n  note: Do not send an assistant OAuth token directly to /v1; API keys are for direct API integrations.\n"
source_yaml_url: https://artifacts.apis.io/shor/authentication/shor-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Payroll
- Employer of Record
- Contractors
- Global Hiring
- Payments
- Human Resources
- MCP
---
