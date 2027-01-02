---
anonymous_access: false
api_key_in: []
api_specs:
- filename: straddle-accounts-api-openapi.yml
  format: yaml
  label: Straddle Accounts API
  slug: straddle-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-accounts-api-openapi.yml
- filename: straddle-balance-activity-api-openapi.yml
  format: yaml
  label: Straddle Balance Activity API
  slug: straddle-balance-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-balance-activity-api-openapi.yml
- filename: straddle-balances-api-openapi.yml
  format: yaml
  label: Straddle Balances API
  slug: straddle-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-balances-api-openapi.yml
- filename: straddle-balancesweeps-api-openapi.yml
  format: yaml
  label: Straddle Balance Sweeps API
  slug: straddle-balancesweeps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-balancesweeps-api-openapi.yml
- filename: straddle-balancetransfers-api-openapi.yml
  format: yaml
  label: Straddle Balance Transfers API
  slug: straddle-balancetransfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-balancetransfers-api-openapi.yml
- filename: straddle-bridge-api-openapi.yml
  format: yaml
  label: Straddle Bridge API
  slug: straddle-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-bridge-api-openapi.yml
- filename: straddle-bridgesessionsv1-api-openapi.yml
  format: yaml
  label: Straddle Bridge Sessions V1 API
  slug: straddle-bridgesessionsv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-bridgesessionsv1-api-openapi.yml
- filename: straddle-capabilityrequests-api-openapi.yml
  format: yaml
  label: Straddle Capability Requests API
  slug: straddle-capabilityrequests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-capabilityrequests-api-openapi.yml
- filename: straddle-charge-api-openapi.yml
  format: yaml
  label: Straddle Charge API
  slug: straddle-charge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-charge-api-openapi.yml
- filename: straddle-customers-api-openapi.yml
  format: yaml
  label: Straddle Customers API
  slug: straddle-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-customers-api-openapi.yml
- filename: straddle-funding-events-api-openapi.yml
  format: yaml
  label: Straddle Funding Events API
  slug: straddle-funding-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-funding-events-api-openapi.yml
- filename: straddle-linkedbankaccounts-api-openapi.yml
  format: yaml
  label: Straddle Linked Bank Accounts API
  slug: straddle-linkedbankaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-linkedbankaccounts-api-openapi.yml
- filename: straddle-organizations-api-openapi.yml
  format: yaml
  label: Straddle Organizations API
  slug: straddle-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-organizations-api-openapi.yml
- filename: straddle-paykeys-api-openapi.yml
  format: yaml
  label: Straddle Paykeys API
  slug: straddle-paykeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-paykeys-api-openapi.yml
- filename: straddle-payments-api-openapi.yml
  format: yaml
  label: Straddle Payments API
  slug: straddle-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-payments-api-openapi.yml
- filename: straddle-payout-api-openapi.yml
  format: yaml
  label: Straddle Payout API
  slug: straddle-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-payout-api-openapi.yml
- filename: straddle-plans-api-openapi.yml
  format: yaml
  label: Straddle Plans API
  slug: straddle-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-plans-api-openapi.yml
- filename: straddle-reports-api-openapi.yml
  format: yaml
  label: Straddle Reports API
  slug: straddle-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-reports-api-openapi.yml
- filename: straddle-representatives-api-openapi.yml
  format: yaml
  label: Straddle Representatives API
  slug: straddle-representatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-representatives-api-openapi.yml
- filename: straddle-subscriptions-api-openapi.yml
  format: yaml
  label: Straddle Subscriptions API
  slug: straddle-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-subscriptions-api-openapi.yml
- filename: straddle-account-settings-api-openapi.yml
  format: yaml
  label: Straddle Account Settings API
  slug: straddle-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/straddle/openapi/straddle-account-settings-api-openapi.yml
auth_types: []
description: Authentication schemes for Straddle API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Straddle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Straddle declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Straddle
provider_slug: straddle
scheme_count: 2
schemes:
- environments:
  - https://sandbox.straddle.com
  - https://production.straddle.com
  evidence: Each request must include a valid API key in the `Authorization` header as a Bearer token.
  format: JWT
  header: Authorization
  how_to_obtain: Obtain an API key from the Straddle Dashboard (see “Obtaining your API key” section).
  location: header
  name: Bearer Token
  spec_scheme: Bearer (http, bearer, bearerFormat JWT)
  type: http-bearer
- dynamic_client_registration: https://mcp.straddle.com/register
  evidence: https://docs.straddle.com/developer-tools/mcp/install.md
  flows:
  - authorization_code
  metadata: https://mcp.straddle.com/.well-known/oauth-authorization-server
  name: API MCP OAuth 2.0 (Clerk)
  note: Applies to the hosted API MCP server only; the REST API itself uses bearer API keys.
  pkce: S256
  scopes:
  - straddle
  surface: https://mcp.straddle.com/mcp
  type: oauth2
slug: straddle-authentication
source_filename: straddle-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.straddle.com/developer-tools/mcp/safety.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.straddle.com/api-reference/authentication.md\nsources:\n- https://docs.straddle.com/developer-tools/mcp/safety.md\n- https://docs.straddle.com/api-reference/authentication.md\n- https://docs.straddle.com/guides/bridge/paykeys.md\n- https://docs.straddle.com/guides/bridge/plaid-token.md\ndescription: Authentication schemes for Straddle API\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: Each request must include a valid API key in the `Authorization` header as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: \"Obtain an API key from the Straddle Dashboard (see \\u201CObtaining your API key\\u201D section).\"\n  format: JWT\n  environments:\n  - https://sandbox.straddle.com\n  - https://production.straddle.com\n  spec_scheme: Bearer (http, bearer, bearerFormat JWT)\n- type: oauth2\n  name: API MCP OAuth 2.0 (Clerk)\n  surface:\
  \ https://mcp.straddle.com/mcp\n  flows:\n  - authorization_code\n  pkce: S256\n  scopes:\n  - straddle\n  dynamic_client_registration: https://mcp.straddle.com/register\n  metadata: https://mcp.straddle.com/.well-known/oauth-authorization-server\n  evidence: https://docs.straddle.com/developer-tools/mcp/install.md\n  note: Applies to the hosted API MCP server only; the REST API itself uses bearer API keys.\nnote: The REST API authenticates with bearer API keys (separate sandbox and production keys). OAuth 2.0 is offered only for the hosted API MCP server.\ndocs: https://docs.straddle.com/api-reference/authentication.md\naccount_scoping:\n  header: Straddle-Account-Id\n  docs: https://docs.straddle.com/developer-tools/mcp/account-scoping.md\n"
source_yaml_url: https://artifacts.apis.io/straddle/authentication/straddle-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- ACH
- Pay by Bank
- Open Banking
- Identity Verification
- KYC
- Fraud Prevention
- Embedded Payments
- Fintech
---
