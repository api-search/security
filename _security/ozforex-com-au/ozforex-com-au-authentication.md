---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ozforex-com-au-payments-api-openapi.yml
  format: yaml
  label: OFX Payments API
  slug: payments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-payments-api-openapi.yml
- filename: ozforex-com-au-users-api-openapi.yml
  format: yaml
  label: OFX Users API
  slug: users
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-users-api-openapi.yml
- filename: ozforex-com-au-rates-api-openapi.yml
  format: yaml
  label: OFX Rates API
  slug: rates
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-rates-api-openapi.yml
- filename: ozforex-com-au-account-access-api-openapi.yml
  format: yaml
  label: OFX Account Access API
  slug: ozforex-com-au-account-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-account-access-api-openapi.yml
- filename: ozforex-com-au-accounts-api-openapi.yml
  format: yaml
  label: OFX Accounts API
  slug: ozforex-com-au-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-accounts-api-openapi.yml
- filename: ozforex-com-au-balances-api-openapi.yml
  format: yaml
  label: OFX Balances API
  slug: ozforex-com-au-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-balances-api-openapi.yml
- filename: ozforex-com-au-bank-accounts-api-openapi.yml
  format: yaml
  label: OFX Bank Accounts API
  slug: ozforex-com-au-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-bank-accounts-api-openapi.yml
- filename: ozforex-com-au-beneficiaries-api-openapi.yml
  format: yaml
  label: OFX Beneficiaries API
  slug: ozforex-com-au-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-beneficiaries-api-openapi.yml
- filename: ozforex-com-au-conversions-api-openapi.yml
  format: yaml
  label: OFX Conversions API
  slug: ozforex-com-au-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-conversions-api-openapi.yml
- filename: ozforex-com-au-deals-api-openapi.yml
  format: yaml
  label: OFX Deals API
  slug: ozforex-com-au-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-deals-api-openapi.yml
- filename: ozforex-com-au-events-api-openapi.yml
  format: yaml
  label: OFX Events API
  slug: ozforex-com-au-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-events-api-openapi.yml
- filename: ozforex-com-au-payment-batches-api-openapi.yml
  format: yaml
  label: OFX Payment Batches API
  slug: ozforex-com-au-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-payment-batches-api-openapi.yml
- filename: ozforex-com-au-quotes-api-openapi.yml
  format: yaml
  label: OFX Quotes API
  slug: ozforex-com-au-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-quotes-api-openapi.yml
- filename: ozforex-com-au-reference-api-openapi.yml
  format: yaml
  label: OFX Reference API
  slug: ozforex-com-au-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-reference-api-openapi.yml
- filename: ozforex-com-au-subscriptions-api-openapi.yml
  format: yaml
  label: OFX Subscriptions API
  slug: ozforex-com-au-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-subscriptions-api-openapi.yml
- filename: ozforex-com-au-transactions-api-openapi.yml
  format: yaml
  label: OFX Transactions API
  slug: ozforex-com-au-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-transactions-api-openapi.yml
- filename: ozforex-com-au-virtual-accounts-api-openapi.yml
  format: yaml
  label: OFX Virtual Accounts API
  slug: ozforex-com-au-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-virtual-accounts-api-openapi.yml
- filename: ozforex-com-au-wallets-api-openapi.yml
  format: yaml
  label: OFX Wallets API
  slug: ozforex-com-au-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-wallets-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: OFX Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: OFX secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: OFX
provider_slug: ozforex-com-au
scheme_count: 3
schemes:
- description: TPP client credential authorisation flow with the ASPSP
  flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: TPPOAuth2Security
  sources:
  - openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml
  - openapi/ozforex-com-au-batch-payments-api-openapi.yml
  - openapi/ozforex-com-au-payments-api-openapi.yml
  - openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml
  - openapi/ozforex-com-au-rates-api-openapi.yml
  - openapi/ozforex-com-au-users-api-openapi.yml
  type: oauth2
- description: OAuth flow, it is required when the PSU needs to perform SCA with the ASPSP when a TPP wants to access an ASPSP resource owned by the PSU
  flows:
  - authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: PSUOAuth2Security
  sources:
  - openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml
  - openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml
  - openapi/ozforex-com-au-users-api-openapi.yml
  type: oauth2
- in: header
  name: AuthorizationHeader
  parameter: Authorization
  sources:
  - openapi/ozforex-com-au-ncp-beneficiaries-api-openapi.yml
  - openapi/ozforex-com-au-ncp-conversions-api-openapi.yml
  - openapi/ozforex-com-au-ncp-payments-api-openapi.yml
  - openapi/ozforex-com-au-ncp-rates-api-openapi.yml
  - openapi/ozforex-com-au-ncp-users-api-openapi.yml
  - openapi/ozforex-com-au-ncp-wallets-api-openapi.yml
  - openapi/ozforex-com-au-ncp-webhooks-api-openapi.yml
  type: apiKey
slug: ozforex-com-au-authentication
source_filename: ozforex-com-au-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api-docs.ofx.com/docs/payments-api/c338b3f76411d-introduction\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: TPPOAuth2Security\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n    scopes: 1\n  description: TPP client credential authorisation flow with the ASPSP\n  sources:\n  - openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml\n  - openapi/ozforex-com-au-batch-payments-api-openapi.yml\n  - openapi/ozforex-com-au-payments-api-openapi.yml\n  - openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml\n  - openapi/ozforex-com-au-rates-api-openapi.yml\n  - openapi/ozforex-com-au-users-api-openapi.yml\n- name: PSUOAuth2Security\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize\n\
  \    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n    scopes: 1\n  description: OAuth flow, it is required when the PSU needs to perform SCA with the ASPSP when a TPP wants to access an ASPSP resource owned by the PSU\n  sources:\n  - openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml\n  - openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml\n  - openapi/ozforex-com-au-users-api-openapi.yml\n- name: AuthorizationHeader\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/ozforex-com-au-ncp-beneficiaries-api-openapi.yml\n  - openapi/ozforex-com-au-ncp-conversions-api-openapi.yml\n  - openapi/ozforex-com-au-ncp-payments-api-openapi.yml\n  - openapi/ozforex-com-au-ncp-rates-api-openapi.yml\n  - openapi/ozforex-com-au-ncp-users-api-openapi.yml\n  - openapi/ozforex-com-au-ncp-wallets-api-openapi.yml\n  - openapi/ozforex-com-au-ncp-webhooks-api-openapi.yml\nderived_from: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml,\
  \ openapi/ozforex-com-au-batch-payments-api-openapi.yml, openapi/ozforex-com-au-ncp-beneficiaries-api-openapi.yml, openapi/ozforex-com-au-ncp-conversions-api-openapi.yml, openapi/ozforex-com-au-ncp-payments-api-openapi.yml, openapi/ozforex-com-au-ncp-rates-api-openapi.yml, openapi/ozforex-com-au-ncp-users-api-openapi.yml, openapi/ozforex-com-au-ncp-wallets-api-openapi.yml, openapi/ozforex-com-au-ncp-webhooks-api-openapi.yml, openapi/ozforex-com-au-payments-api-openapi.yml, openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml, openapi/ozforex-com-au-rates-api-openapi.yml ...\ndocs: https://api-docs.ofx.com/docs/payments-api/c338b3f76411d-introduction\ndocs_notes:\n- quote: A Refresh token expires in 7776000 seconds (90 days).\n  source: https://api-docs.ofx.com/docs/payments-api/c338b3f76411d-introduction\n- quote: Access token expires in 30 mins and refresh token expires in 90 days. You can refresh the access token as below.\n  source: https://api-docs.ofx.com/docs/aisp-api/ZG9jOjQ1Mg-introduction\n\
  - quote: To access the Users API, when generating a token, make sure to use the scope \"payments+users\".\n  source: https://api-docs.ofx.com/docs/payments-api/c7acb4177ae13-users-api\n- quote: Add `Scope = business`and `Grant type = Authorization Code`\n  source: https://api-docs.ofx.com/docs/ofx-ncp-apis/mglx0acynko37-o-auth-2-0-setup-guide\n- quote: Auth URL = https://beta.api.ofx.com/v1/oauth/authorize` and `Access Token URL = https://beta.api.ofx.com/v1/oauth/token\n  source: https://api-docs.ofx.com/docs/ofx-ncp-apis/mglx0acynko37-o-auth-2-0-setup-guide\ngrant_types_documented:\n- client_credentials\n- authorization_code\n- refresh_token\ncredential_onboarding: API apps are created by OFX in the sandbox after a developer registers at https://developer.ofx.com/accounts/create and the registration is approved.\ndocs_all:\n- https://api-docs.ofx.com/docs/payments-api/c338b3f76411d-introduction\n- https://api-docs.ofx.com/docs/rates-api/4b402d5ab3edd-introduction\n- https://api-docs.ofx.com/docs/aisp-api/ZG9jOjQ1Mg-introduction\n\
  - https://api-docs.ofx.com/docs/ofx-ncp-apis/mglx0acynko37-o-auth-2-0-setup-guide\n"
source_yaml_url: https://artifacts.apis.io/ozforex-com-au/authentication/ozforex-com-au-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Payments
- Foreign Exchange
- International Payments
- Money Transfer
- Currency Rates
- Open Banking
- Financial Services
- Fintech
---
