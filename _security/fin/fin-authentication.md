---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fin-authentication-api-openapi.yml
  format: yaml
  label: Fin.com Authentication API (Orchestration)
  slug: fin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-authentication-api-openapi.yml
- filename: fin-balances-api-openapi.yml
  format: yaml
  label: Fin.com Balances API (Orchestration)
  slug: fin-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-balances-api-openapi.yml
- filename: fin-beneficiaries-api-openapi.yml
  format: yaml
  label: Fin.com Beneficiaries API (v4)
  slug: fin-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-beneficiaries-api-openapi.yml
- filename: fin-catalogue-api-openapi.yml
  format: yaml
  label: Fin.com Catalogue API (Orchestration)
  slug: fin-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-catalogue-api-openapi.yml
- filename: fin-customers-api-openapi.yml
  format: yaml
  label: Fin.com Customers API (v4)
  slug: fin-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-customers-api-openapi.yml
- filename: fin-transactions-api-openapi.yml
  format: yaml
  label: Fin.com Transactions API (Orchestration)
  slug: fin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transactions-api-openapi.yml
- filename: fin-virtual-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Virtual Accounts API (Orchestration)
  slug: fin-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-virtual-accounts-api-openapi.yml
- filename: fin-webhooks-api-openapi.yml
  format: yaml
  label: Fin.com Webhooks API (Orchestration)
  slug: fin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhooks-api-openapi.yml
- filename: fin-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Accounts API (v4)
  slug: fin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-accounts-api-openapi.yml
- filename: fin-audit-log-api-openapi.yml
  format: yaml
  label: Fin.com Audit log API (v4)
  slug: fin-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-audit-log-api-openapi.yml
- filename: fin-crypto-orchestration-api-openapi.yml
  format: yaml
  label: Fin.com Crypto Orchestration API
  slug: fin-crypto-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-crypto-orchestration-api-openapi.yml
- filename: fin-events-api-openapi.yml
  format: yaml
  label: Fin.com Events API (v4)
  slug: fin-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-events-api-openapi.yml
- filename: fin-fees-fx-rates-api-openapi.yml
  format: yaml
  label: Fin.com Fees & FX Rates API (Orchestration)
  slug: fin-fees-fx-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-fees-fx-rates-api-openapi.yml
- filename: fin-funding-wallets-and-withdrawals-api-openapi.yml
  format: yaml
  label: Fin.com Funding wallets and withdrawals API (v4)
  slug: fin-funding-wallets-and-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-funding-wallets-and-withdrawals-api-openapi.yml
- filename: fin-organisation-api-openapi.yml
  format: yaml
  label: Fin.com Organisation API (v4)
  slug: fin-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-organisation-api-openapi.yml
- filename: fin-requests-for-information-api-openapi.yml
  format: yaml
  label: Fin.com Requests for information API (v4)
  slug: fin-requests-for-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-requests-for-information-api-openapi.yml
- filename: fin-sandbox-money-api-openapi.yml
  format: yaml
  label: Fin.com Sandbox money API (v4)
  slug: fin-sandbox-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-sandbox-money-api-openapi.yml
- filename: fin-transfers-api-openapi.yml
  format: yaml
  label: Fin.com Transfers API (v4)
  slug: fin-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transfers-api-openapi.yml
- filename: fin-usdc-wallets-and-balances-api-openapi.yml
  format: yaml
  label: Fin.com USDC wallets and balances API (v4)
  slug: fin-usdc-wallets-and-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-usdc-wallets-and-balances-api-openapi.yml
- filename: fin-verification-api-openapi.yml
  format: yaml
  label: Fin.com Verification API (v4)
  slug: fin-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-verification-api-openapi.yml
- filename: fin-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Fin.com Webhook endpoints API (v4)
  slug: fin-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhook-endpoints-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fin.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fin.com secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Fin.com
provider_slug: fin
scheme_count: 2
schemes:
- access_levels:
  - Full access
  - Restricted (scoped)
  api: Fin.com API v4
  description: 'API key sent as Authorization: Bearer <key>.'
  docs: https://docs.fin.com/get-started/authentication
  ip_allowlist: up to 50 entries per key
  key_prefixes:
    production: fin_live_
    sandbox: fin_test_
  name: apiKey
  revocation: a revoked key stops within 60 seconds
  rolling: the old key can keep working for 1 hour, 24 hours or 7 days
  scheme: bearer
  sources:
  - openapi/_original/fin-v4-openapi.json
  type: http
- api: Fin.com Orchestration API
  bearerFormat: JWT
  description: Access token issued by POST /v1/oauth/token from a client_id and client_secret, renewed at POST /v1/oauth/refresh-token. The provider calls it a modified OAuth 2.0 client credential flow; the contract declares it as http bearer.
  docs: https://developer.fin.com/api-reference/authentication/issue-a-token
  name: bearerAuth
  sandbox_token_endpoint: https://sandbox.api.fin.com/v1/oauth/token
  scheme: bearer
  sources:
  - openapi/_original/fin-openapi.yml
  token_endpoint: https://api.fin.com/v1/oauth/token
  type: http
slug: fin-authentication
source_filename: fin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/_original/fin-openapi.yml\n- openapi/_original/fin-v4-openapi.json\n- https://docs.fin.com/get-started/authentication\n- https://developer.fin.com/api-reference/authentication/issue-a-token\ndocs: https://docs.fin.com/get-started/authentication\nsummary:\n  types:\n  - http\n  notes: Fin.com documents two APIs with different credentials. The version 4 API takes an API key as a bearer token. The\n    Orchestration API exchanges a client_id and client_secret for a bearer JWT and a refresh token.\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  api: Fin.com API v4\n  description: 'API key sent as Authorization: Bearer <key>.'\n  key_prefixes:\n    sandbox: fin_test_\n    production: fin_live_\n  access_levels:\n  - Full access\n  - Restricted (scoped)\n  ip_allowlist: up to 50 entries per key\n  rolling: the old key can keep working for 1 hour, 24 hours or 7 days\n  revocation: a revoked key stops within\
  \ 60 seconds\n  docs: https://docs.fin.com/get-started/authentication\n  sources:\n  - openapi/_original/fin-v4-openapi.json\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  api: Fin.com Orchestration API\n  description: Access token issued by POST /v1/oauth/token from a client_id and client_secret, renewed at POST /v1/oauth/refresh-token.\n    The provider calls it a modified OAuth 2.0 client credential flow; the contract declares it as http bearer.\n  token_endpoint: https://api.fin.com/v1/oauth/token\n  sandbox_token_endpoint: https://sandbox.api.fin.com/v1/oauth/token\n  docs: https://developer.fin.com/api-reference/authentication/issue-a-token\n  sources:\n  - openapi/_original/fin-openapi.yml\napi_key_scopes:\n- scope: organisation:read\n  operations:\n  - getOrganisation\n  - getCapabilities\n- scope: audit_log:read\n  operations:\n  - listAuditLog\n- scope: customers:read\n  operations:\n  - listCustomers\n  - getCustomer\n  - listCustomerPeople\n  -\
  \ listRequestsForInformation\n  - getRequestForInformation\n  - getCustomerVerification\n  - getPersonVerification\n  - getRequestForInformationItem\n- scope: customers:write\n  operations:\n  - createCustomer\n  - updateCustomer\n  - createCustomerLink\n  - createCustomerPersonLink\n- scope: customers:delete\n  operations:\n  - deleteCustomer\n- scope: customers:start_again\n  operations:\n  - startCustomerAgain\n- scope: customers:verify\n  operations:\n  - sendCustomerDetails\n  - sendCustomerAnswers\n  - sendCustomerDocument\n  - submitCustomerVerification\n  - sendPersonDetails\n  - sendPersonAnswers\n  - sendPersonDocument\n  - submitPersonVerification\n  - sendCustomerSelfie\n  - addVerificationPerson\n  - changeVerificationPerson\n  - removeVerificationPerson\n- scope: customers:answer\n  operations:\n  - answerRequestForInformationItem\n  - addRequestForInformationFile\n  - submitRequestForInformationItem\n- scope: webhooks:read\n  operations:\n  - listWebhookEndpoints\n  - getWebhookEndpoint\n\
  - scope: webhooks:write\n  operations:\n  - createWebhookEndpoint\n  - updateWebhookEndpoint\n  - deleteWebhookEndpoint\n- scope: events:redeliver\n  operations:\n  - sendWebhookTestEvent\n  - redeliverFailedWebhookDeliveries\n  - redeliverEvent\n- scope: events:read\n  operations:\n  - listEvents\n  - getEvent\n- scope: accounts:read\n  operations:\n  - listAccounts\n  - getAccount\n  - listCustomerAccounts\n- scope: accounts:write\n  operations:\n  - createCustomerAccount\n- scope: money:read\n  operations:\n  - listTransfers\n  - getTransfer\n  - listBeneficiaries\n  - getBeneficiary\n  - getBeneficiaryById\n  - getBalance\n  - getCustomerBalance\n  - listFundingWallets\n  - listVirtualAccounts\n  - getVirtualAccount\n- scope: money:write\n  operations:\n  - createTransfer\n  - cancelTransfer\n  - retryWallet\n  - turnOnCustomerWallet\n  - tagTransfer\n  - openVirtualAccount\n  - changeVirtualAccountNetwork\n- scope: money:withdraw\n  operations:\n  - cancelTransfer\n  - createWithdrawal\n\
  - scope: beneficiaries:write\n  operations:\n  - addBeneficiary\n  - setBeneficiaryHolderType\n  - removeBeneficiary\n- scope: money:simulate\n  operations:\n  - getSandboxTestFunds\n  - simulateWalletDeposit\n  - simulateCustomerDeposit\n  - completeTransferInSandbox\n  - failTransferInSandbox\n  - returnTransferInSandbox\n- scope: funding_wallets:write\n  operations:\n  - addFundingWallet\n  - removeFundingWallet\n"
source_yaml_url: https://artifacts.apis.io/fin/authentication/fin-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Payments
- Cross-Border Payments
- Stablecoins
- Fintech
- Money Movement
- Foreign Exchange
- Virtual Accounts
- Cryptocurrency
---
