---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: costory-io-access-api-openapi.yml
  format: yaml
  label: Costory Access API
  slug: costory-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-access-api-openapi.yml
- filename: costory-io-admin-api-openapi.yml
  format: yaml
  label: Costory Admin API
  slug: costory-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-api-openapi.yml
- filename: costory-io-admin-billing-datasources-api-openapi.yml
  format: yaml
  label: Costory Admin Billing Datasources API
  slug: costory-io-admin-billing-datasources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-billing-datasources-api-openapi.yml
- filename: costory-io-admin-teams-api-openapi.yml
  format: yaml
  label: Costory Admin Teams API
  slug: costory-io-admin-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-teams-api-openapi.yml
- filename: costory-io-alerts-v2-api-openapi.yml
  format: yaml
  label: Costory Alerts V2 API
  slug: costory-io-alerts-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-alerts-v2-api-openapi.yml
- filename: costory-io-budgets-api-openapi.yml
  format: yaml
  label: Costory Budgets API
  slug: costory-io-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-budgets-api-openapi.yml
- filename: costory-io-custom-metrics-api-openapi.yml
  format: yaml
  label: Costory Custom Metrics API
  slug: costory-io-custom-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-custom-metrics-api-openapi.yml
- filename: costory-io-dashboards-api-openapi.yml
  format: yaml
  label: Costory Dashboards API
  slug: costory-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-dashboards-api-openapi.yml
- filename: costory-io-dimensions-api-openapi.yml
  format: yaml
  label: Costory Dimensions API
  slug: costory-io-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-dimensions-api-openapi.yml
- filename: costory-io-enrichments-api-openapi.yml
  format: yaml
  label: Costory Enrichments API
  slug: costory-io-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-enrichments-api-openapi.yml
- filename: costory-io-events-api-openapi.yml
  format: yaml
  label: Costory Events API
  slug: costory-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-events-api-openapi.yml
- filename: costory-io-metrics-api-openapi.yml
  format: yaml
  label: Costory Metrics API
  slug: costory-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-metrics-api-openapi.yml
- filename: costory-io-query-costs-api-openapi.yml
  format: yaml
  label: Costory Query Costs API
  slug: costory-io-query-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-query-costs-api-openapi.yml
- filename: costory-io-reports-api-openapi.yml
  format: yaml
  label: Costory Reports API
  slug: costory-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-reports-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Costory Authentication
name_suffix: Authentication
oauth_flows: []
overview: Costory secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Costory
provider_slug: costory-io
scheme_count: 2
schemes:
- description: API token for authentication (or Admin API key). The token is scoped per organization and can be retrieved in the Organization Switcher.
  in: header
  name: apiKeyAuth
  parameter: x-api-token
  sources:
  - openapi/costory-io-openapi.yml
  type: apiKey
- bearerFormat: JWT or Clerk ak_* API key
  description: 'Send `Authorization: Bearer <credential>` using either a Clerk session JWT or a Clerk API key (`ak_*`). API keys may identify a user (`user_*`) or organization (`org_*`) principal and are generated in the Clerk Dashboard under API keys.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/costory-io-openapi.yml
  type: http
slug: costory-io-authentication
source_filename: costory-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/costory-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-token\n  description: API token for authentication (or Admin API key). The token is scoped per organization\n    and can be retrieved in the Organization Switcher.\n  sources:\n  - openapi/costory-io-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT or Clerk ak_* API key\n  description: 'Send `Authorization: Bearer <credential>` using either a Clerk session JWT or\n    a Clerk API key (`ak_*`). API keys may identify a user (`user_*`) or organization (`org_*`)\n    principal and are generated in the Clerk Dashboard under API keys.'\n  sources:\n  - openapi/costory-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/costory-io/authentication/costory-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- FinOps
- Cloud Cost Management
- Cost Allocation
- MCP
- Budgets
- Alerts
- Kubernetes
- LLM Cost
---
