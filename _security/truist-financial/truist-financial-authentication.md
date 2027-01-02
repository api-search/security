---
anonymous_access: false
api_key_in: []
api_specs:
- filename: truist-financial-accounts-api-openapi.yml
  format: yaml
  label: Truist Financial Accounts API
  slug: truist-financial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-accounts-api-openapi.yml
- filename: truist-financial-commercial-accounts-api-openapi.yml
  format: yaml
  label: Truist Financial Commercial Accounts API
  slug: truist-financial-commercial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-commercial-accounts-api-openapi.yml
- filename: truist-financial-commercial-transactions-api-openapi.yml
  format: yaml
  label: Truist Financial Commercial Transactions API
  slug: truist-financial-commercial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-commercial-transactions-api-openapi.yml
- filename: truist-financial-transactions-api-openapi.yml
  format: yaml
  label: Truist Financial Transactions API
  slug: truist-financial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-transactions-api-openapi.yml
- filename: bbandt-corp-commercial-account-balance-api-openapi.yml
  format: yaml
  label: Truist Commercial Account Balance API
  slug: truist-commercial-account-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-commercial-account-balance-api-openapi.yml
- filename: bbandt-corp-credit-transfers-account-list-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Account List API
  slug: truist-credit-transfers-account-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-account-list-api-openapi.yml
- filename: bbandt-corp-credit-transfers-acknowledge-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Acknowledge API
  slug: truist-credit-transfers-acknowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-acknowledge-api-openapi.yml
- filename: bbandt-corp-credit-transfers-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers API
  slug: truist-credit-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-api-openapi.yml
- filename: bbandt-corp-credit-transfers-approval-reject-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Approval/Reject API
  slug: truist-credit-transfers-approval-reject-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-approval-reject-api-openapi.yml
- filename: bbandt-corp-event-notification-subscriptions-api-openapi.yml
  format: yaml
  label: Truist Event Notification Subscriptions API
  slug: truist-event-notification-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-event-notification-subscriptions-api-openapi.yml
- filename: bbandt-corp-event-notifications-api-openapi.yml
  format: yaml
  label: Truist Event Notifications API
  slug: truist-event-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-event-notifications-api-openapi.yml
- filename: bbandt-corp-location-information-api-openapi.yml
  format: yaml
  label: Truist Location Information API
  slug: truist-location-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-location-information-api-openapi.yml
- filename: bbandt-corp-money-movement-api-openapi.yml
  format: yaml
  label: Truist Money Movement API
  slug: truist-money-movement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-money-movement-api-openapi.yml
- filename: bbandt-corp-oauth-2-0-api-openapi.yml
  format: yaml
  label: Truist OAuth 2.0 API
  slug: truist-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-oauth-2-0-api-openapi.yml
- filename: bbandt-corp-personal-information-api-openapi.yml
  format: yaml
  label: Truist Personal Information API
  slug: truist-personal-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-personal-information-api-openapi.yml
- filename: bbandt-corp-recipients-api-openapi.yml
  format: yaml
  label: Truist Recipients API
  slug: truist-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-recipients-api-openapi.yml
- filename: bbandt-corp-user-consent-api-openapi.yml
  format: yaml
  label: Truist User Consent API
  slug: truist-user-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-user-consent-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Truist Financial Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: Truist Financial secures its APIs with oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: Truist Financial
provider_slug: truist-financial
scheme_count: 2
schemes:
- flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://api.truist.com/oauth2/token
  name: OAuth2
  sources:
  - openapi/truist-commercial-account-transactions-openapi.yml
  - openapi/truist-commercial-accounts-openapi.yml
  type: oauth2
- flows:
  - authorizationUrl: https://api.truist.com/oauth2/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://api.truist.com/oauth2/token
  name: OAuth2
  sources:
  - openapi/truist-personal-small-business-accounts-openapi.yml
  - openapi/truist-personal-small-business-transactions-openapi.yml
  type: oauth2
slug: truist-financial-authentication
source_filename: truist-financial-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/truist-commercial-account-transactions-openapi.yml, openapi/truist-commercial-accounts-openapi.yml,\n  openapi/truist-personal-small-business-accounts-openapi.yml, openapi/truist-personal-small-business-transactions-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.truist.com/oauth2/token\n    scopes: 1\n  sources:\n  - openapi/truist-commercial-account-transactions-openapi.yml\n  - openapi/truist-commercial-accounts-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.truist.com/oauth2/authorize\n    tokenUrl: https://api.truist.com/oauth2/token\n    scopes: 1\n  sources:\n  - openapi/truist-personal-small-business-accounts-openapi.yml\n  - openapi/truist-personal-small-business-transactions-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/truist-financial/authentication/truist-financial-authentication.yml
summary_line: oauth2 · 2 schemes
tags:
- Banking
- Financial Services
- Open Banking
- Commercial Banking
- Consumer Banking
- Payments
- Account
- Transaction
- Fortune 500
- Truist
- BB&T
---
