---
anonymous_access: false
api_key_in: []
api_specs:
- filename: decisionmodels-io-account-api-openapi.yml
  format: yaml
  label: Decision Models Account API
  slug: decisionmodels-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-account-api-openapi.yml
- filename: decisionmodels-io-api-keys-api-openapi.yml
  format: yaml
  label: Decision Models Api Keys API
  slug: decisionmodels-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-api-keys-api-openapi.yml
- filename: decisionmodels-io-auth-api-openapi.yml
  format: yaml
  label: Decision Models Auth API
  slug: decisionmodels-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-auth-api-openapi.yml
- filename: decisionmodels-io-balance-api-openapi.yml
  format: yaml
  label: Decision Models Balance API
  slug: decisionmodels-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-balance-api-openapi.yml
- filename: decisionmodels-io-billing-api-openapi.yml
  format: yaml
  label: Decision Models Billing API
  slug: decisionmodels-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-billing-api-openapi.yml
- filename: decisionmodels-io-dashboard-api-openapi.yml
  format: yaml
  label: Decision Models Dashboard API
  slug: decisionmodels-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-dashboard-api-openapi.yml
- filename: decisionmodels-io-decisions-api-openapi.yml
  format: yaml
  label: Decision Models Decisions API
  slug: decisionmodels-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-decisions-api-openapi.yml
- filename: decisionmodels-io-dpa-api-openapi.yml
  format: yaml
  label: Decision Models Dpa API
  slug: decisionmodels-io-dpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-dpa-api-openapi.yml
- filename: decisionmodels-io-hosting-api-openapi.yml
  format: yaml
  label: Decision Models Hosting API
  slug: decisionmodels-io-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-hosting-api-openapi.yml
- filename: decisionmodels-io-legal-api-openapi.yml
  format: yaml
  label: Decision Models Legal API
  slug: decisionmodels-io-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-legal-api-openapi.yml
- filename: decisionmodels-io-models-api-openapi.yml
  format: yaml
  label: Decision Models Models API
  slug: decisionmodels-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-models-api-openapi.yml
- filename: decisionmodels-io-multimodal-api-openapi.yml
  format: yaml
  label: Decision Models Multimodal API
  slug: decisionmodels-io-multimodal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-multimodal-api-openapi.yml
- filename: decisionmodels-io-network-api-openapi.yml
  format: yaml
  label: Decision Models Network API
  slug: decisionmodels-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-network-api-openapi.yml
- filename: decisionmodels-io-promo-api-openapi.yml
  format: yaml
  label: Decision Models Promo API
  slug: decisionmodels-io-promo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-promo-api-openapi.yml
- filename: decisionmodels-io-session-api-openapi.yml
  format: yaml
  label: Decision Models Session API
  slug: decisionmodels-io-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-session-api-openapi.yml
- filename: decisionmodels-io-systemone-api-openapi.yml
  format: yaml
  label: Decision Models Systemone API
  slug: decisionmodels-io-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-systemone-api-openapi.yml
- filename: decisionmodels-io-usage-api-openapi.yml
  format: yaml
  label: Decision Models Usage API
  slug: decisionmodels-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-usage-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Decision Models Authentication
name_suffix: Authentication
oauth_flows: []
overview: Decision Models declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Decision Models
provider_slug: decisionmodels-io
scheme_count: 3
schemes:
- description: API clients authenticate with a bearer API key created and revoked in the dashboard. Decision requests also send S1-Region eu for EU-hosted inference. The hosted MCP server at https://api.decisionmodels.io/mcp takes the same bearer key.
  env_var: DECISIONMODELS_API_KEY
  format: 'Authorization: Bearer <API key> (keys prefixed s1_live_)'
  header: Authorization
  in: header
  name: ApiKeyBearer
  scheme: bearer
  type: http
- cookie: s1m_session
  description: Dashboard sign-in session (email magic link or Google OAuth sign-in); state-changing calls also need X-CSRF-Token. Not for API clients.
  in: cookie
  name: DashboardSession
  type: apiKey
- description: Internal service token; not for customers (as declared in the spec).
  header: X-S1I-Internal-Token
  in: header
  name: InternalServiceToken
  type: apiKey
slug: decisionmodels-io-authentication
source_filename: decisionmodels-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/decisionmodels-io-openapi.yml\ndocs: https://decisionmodels.io/docs/quickstart\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <API key> (keys prefixed s1_live_)'\n  description: API clients authenticate with a bearer API key created and revoked in the dashboard. Decision requests also send S1-Region eu for EU-hosted inference. The hosted MCP server at https://api.decisionmodels.io/mcp takes the same bearer key.\n  env_var: DECISIONMODELS_API_KEY\n- name: DashboardSession\n  type: apiKey\n  in: cookie\n  cookie: s1m_session\n  description: Dashboard sign-in session (email magic link or Google OAuth sign-in); state-changing calls also need X-CSRF-Token. Not for API clients.\n- name: InternalServiceToken\n  type: apiKey\n  in: header\n  header: X-S1I-Internal-Token\n  description: Internal service token; not for customers (as declared\
  \ in the spec).\n"
source_yaml_url: https://artifacts.apis.io/decisionmodels-io/authentication/decisionmodels-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Classification
- Content Moderation
- Decision Models
- Machine Learning
- Ticket Routing
- EU-hosted
---
