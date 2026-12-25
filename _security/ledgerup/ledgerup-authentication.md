---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ledgerup-accounts-api-openapi.yml
  format: yaml
  label: LedgerUp Accounts API
  slug: ledgerup-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-accounts-api-openapi.yml
- filename: ledgerup-contracts-api-openapi.yml
  format: yaml
  label: LedgerUp Contracts API
  slug: ledgerup-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-contracts-api-openapi.yml
- filename: ledgerup-currencies-api-openapi.yml
  format: yaml
  label: LedgerUp Currencies API
  slug: ledgerup-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-currencies-api-openapi.yml
- filename: ledgerup-customers-api-openapi.yml
  format: yaml
  label: LedgerUp Customers API
  slug: ledgerup-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-customers-api-openapi.yml
- filename: ledgerup-events-api-openapi.yml
  format: yaml
  label: LedgerUp Events API
  slug: ledgerup-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-events-api-openapi.yml
- filename: ledgerup-grants-api-openapi.yml
  format: yaml
  label: LedgerUp Grants API
  slug: ledgerup-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-grants-api-openapi.yml
- filename: ledgerup-health-api-openapi.yml
  format: yaml
  label: LedgerUp Health API
  slug: ledgerup-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-health-api-openapi.yml
- filename: ledgerup-invoice-preview-api-openapi.yml
  format: yaml
  label: LedgerUp Invoice Preview API
  slug: ledgerup-invoice-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-invoice-preview-api-openapi.yml
- filename: ledgerup-metrics-api-openapi.yml
  format: yaml
  label: LedgerUp Metrics API
  slug: ledgerup-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-metrics-api-openapi.yml
- filename: ledgerup-prices-api-openapi.yml
  format: yaml
  label: LedgerUp Prices API
  slug: ledgerup-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-prices-api-openapi.yml
- filename: ledgerup-products-api-openapi.yml
  format: yaml
  label: LedgerUp Products API
  slug: ledgerup-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-products-api-openapi.yml
- filename: ledgerup-querying-api-openapi.yml
  format: yaml
  label: LedgerUp Querying API
  slug: ledgerup-querying-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-querying-api-openapi.yml
- filename: ledgerup-rate-cards-api-openapi.yml
  format: yaml
  label: LedgerUp Rate Cards API
  slug: ledgerup-rate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-rate-cards-api-openapi.yml
- filename: ledgerup-refill-configurations-api-openapi.yml
  format: yaml
  label: LedgerUp Refill Configurations API
  slug: ledgerup-refill-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-refill-configurations-api-openapi.yml
- filename: ledgerup-test-api-openapi.yml
  format: yaml
  label: LedgerUp Test API
  slug: ledgerup-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-test-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LedgerUp Authentication
name_suffix: Authentication
oauth_flows: []
overview: LedgerUp secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: LedgerUp
provider_slug: ledgerup
scheme_count: 1
schemes:
- description: LedgerUp API Key.
  docs_quote: 'Send your API key in the x-api-key request header over HTTPS. It is not bearer-token authentication, so a client that sends an Authorization: Bearer header will fail to authenticate.'
  in: header
  name: LedgerUpApiKey
  parameter: x-api-key
  sources:
  - openapi/ledgerup-openapi.yml
  - https://www.ledgerup.ai/docs/api
  type: apiKey
slug: ledgerup-authentication
source_filename: ledgerup-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://www.ledgerup.ai/docs/api\ndocs: https://www.ledgerup.ai/docs/api\ndocs_additional:\n- https://docs.ledgerup.ai/ari/answers/team-and-api\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: LedgerUpApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: LedgerUp API Key.\n  sources:\n  - openapi/ledgerup-openapi.yml\n  - https://www.ledgerup.ai/docs/api\n  docs_quote: \"Send your API key in the x-api-key request header over HTTPS. It is not bearer-token authentication, so a client that sends an Authorization: Bearer header will fail to authenticate.\"\nkey_management:\n  provisioning: \"Request one through your LedgerUp workspace or your account team if you do not already have credentials provisioned.\"\n  credential_types:\n  - name: API keys\n    use: \"for your own scripts and services\"\n  - name: MCP tokens\n    use: \"for connecting an AI assistant that speaks the Model\
  \ Context Protocol\"\n  properties: \"Both are scoped rather than all-or-nothing, expire on a set schedule, and can be revoked at any time.\"\n  audit: \"LedgerUp records when each one was last used, and from where, so you can audit access.\"\n  who_can_manage: \"Creating and revoking them is limited to owners and admins.\"\n  test_keys: \"Only test API keys can call this endpoint (POST /v2/reset, resetNamespace).\"\nnote: The docs say keys are scoped but publish no scope/permission list; the spec declares no oauth2 scheme, so no scopes artifact is written. A 403 response is described as \"API key lacks the required permission\".\n"
source_yaml_url: https://artifacts.apis.io/ledgerup/authentication/ledgerup-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Accounts Receivable
- Billing
- Invoicing
- Collections
- Payment Reconciliation
- AI Agents
- Finance
---
