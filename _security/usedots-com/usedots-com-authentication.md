---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usedots-com-accounts-payable-api-openapi.yml
  format: yaml
  label: Dots Accounts Payable API
  slug: usedots-com-accounts-payable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-accounts-payable-api-openapi.yml
- filename: usedots-com-apps-api-openapi.yml
  format: yaml
  label: Dots Apps API
  slug: usedots-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-apps-api-openapi.yml
- filename: usedots-com-invoices-api-openapi.yml
  format: yaml
  label: Dots Invoices API
  slug: usedots-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-invoices-api-openapi.yml
- filename: usedots-com-metrics-api-openapi.yml
  format: yaml
  label: Dots Metrics API
  slug: usedots-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-metrics-api-openapi.yml
- filename: usedots-com-organizations-api-openapi.yml
  format: yaml
  label: Dots Organizations API
  slug: usedots-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-organizations-api-openapi.yml
- filename: usedots-com-payment-customers-api-openapi.yml
  format: yaml
  label: Dots Payment Customers API
  slug: usedots-com-payment-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payment-customers-api-openapi.yml
- filename: usedots-com-payments-api-openapi.yml
  format: yaml
  label: Dots Payments API
  slug: usedots-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payments-api-openapi.yml
- filename: usedots-com-payout-batches-api-openapi.yml
  format: yaml
  label: Dots Payout Batches API
  slug: usedots-com-payout-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payout-batches-api-openapi.yml
- filename: usedots-com-payout-links-api-openapi.yml
  format: yaml
  label: Dots Payout Links API
  slug: usedots-com-payout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payout-links-api-openapi.yml
- filename: usedots-com-payout-requests-api-openapi.yml
  format: yaml
  label: Dots Payout Requests API
  slug: usedots-com-payout-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payout-requests-api-openapi.yml
- filename: usedots-com-transfer-batches-api-openapi.yml
  format: yaml
  label: Dots Transfer Batches API
  slug: usedots-com-transfer-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-transfer-batches-api-openapi.yml
- filename: usedots-com-transfers-api-openapi.yml
  format: yaml
  label: Dots Transfers API
  slug: usedots-com-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-transfers-api-openapi.yml
- filename: usedots-com-flows-api-openapi.yml
  format: yaml
  label: Dots Flows API
  slug: usedots-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-flows-api-openapi.yml
- filename: usedots-com-payouts-api-openapi.yml
  format: yaml
  label: Dots Payouts API
  slug: usedots-com-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payouts-api-openapi.yml
- filename: usedots-com-transactions-api-openapi.yml
  format: yaml
  label: Dots Transactions API
  slug: usedots-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-transactions-api-openapi.yml
- filename: usedots-com-users-api-openapi.yml
  format: yaml
  label: Dots Users API
  slug: usedots-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dots Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dots secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Dots
provider_slug: usedots-com
scheme_count: 2
schemes:
- description: The Basic token is a URL-safe Base64 encoding of client_id and optionally api_key, sent as "Authorization Basic {token}".
  environments: Keys differ between Sandbox and Production.
  key_types:
  - name: App keys
    use: Authenticate all operations related to that App; found under API Management for the App in the dashboard.
  - name: Organization keys
    use: Authenticate operations across all Apps in the organization (create, update, delete Apps); to act for an App, also send the Api-App-Id header.
  - name: Read-only API keys
    source: https://docs.usedots.com/dots-cli
    use: Named read-only keys created in API Management; requests that create, update, or delete resources are rejected with 403 Forbidden.
  name: api_key
  scheme: basic
  sources:
  - openapi/usedots-com-openapi.yml
  - openapi/usedots-com-v1-openapi.yml
  token_composition:
    client_side: BASE64_ENCODE({client_id}:)
    server_side: BASE64_ENCODE({client_id}:{api_key})
  type: http
- description: A payout agent authenticates with its own credential instead of a Basic token, sent as "Authorization Bearer dots_agent_prod_...". Created through Create a Payout Agent Credential; the response is the only time the token is returned. Limited to its own agent.
  documented_only: true
  name: payout_agent_token
  note: Not declared as a securityScheme in the saved OpenAPI.
  scheme: bearer
  type: http
slug: usedots-com-authentication
source_filename: usedots-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.usedots.com/overview/authentication\ndocs: https://docs.usedots.com/overview/authentication\nderived_from: openapi/usedots-com-openapi.yml, openapi/usedots-com-v1-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: api_key\n  type: http\n  scheme: basic\n  sources:\n  - openapi/usedots-com-openapi.yml\n  - openapi/usedots-com-v1-openapi.yml\n  description: The Basic token is a URL-safe Base64 encoding of client_id and optionally api_key, sent as \"Authorization Basic {token}\".\n  token_composition:\n    client_side: BASE64_ENCODE({client_id}:)\n    server_side: BASE64_ENCODE({client_id}:{api_key})\n  key_types:\n  - name: App keys\n    use: Authenticate all operations related to that App; found under API Management for the App in the dashboard.\n  - name: Organization keys\n    use: Authenticate operations across all Apps in the organization (create, update, delete Apps); to act for an App, also send\
  \ the Api-App-Id header.\n  - name: Read-only API keys\n    use: Named read-only keys created in API Management; requests that create, update, or delete resources are rejected with 403 Forbidden.\n    source: https://docs.usedots.com/dots-cli\n  environments: Keys differ between Sandbox and Production.\n- name: payout_agent_token\n  type: http\n  scheme: bearer\n  documented_only: true\n  description: A payout agent authenticates with its own credential instead of a Basic token, sent as \"Authorization Bearer dots_agent_prod_...\". Created through Create a Payout Agent Credential; the response is the only time the token is returned. Limited to its own agent.\n  note: Not declared as a securityScheme in the saved OpenAPI.\nheaders:\n- Authorization\n- Api-App-Id\nmcp_access:\n  endpoint: https://mcp.dots.dev/mcp\n  description: The hosted MCP server at https://mcp.dots.dev/mcp opens the Dots dashboard to pick the App it can act on; access expires 30 days after you authorize and can be revoked\
  \ under Connected MCP clients.\n  source: https://docs.usedots.com/dots-cli\n  note: The docs describe a dashboard authorization step but do not name the protocol, so no scheme type is asserted.\n"
source_yaml_url: https://artifacts.apis.io/usedots-com/authentication/usedots-com-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Payments
- Payouts
- Fintech
- Global Payouts
- Contractor Payments
- Tax Compliance
---
