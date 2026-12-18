---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: getanchor-co-accounts-api-openapi.yml
  format: yaml
  label: Anchor Accounts API
  slug: getanchor-co-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-accounts-api-openapi.yml
- filename: getanchor-co-banks-api-openapi.yml
  format: yaml
  label: Anchor Banks API
  slug: getanchor-co-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-banks-api-openapi.yml
- filename: getanchor-co-bills-payment-api-openapi.yml
  format: yaml
  label: Anchor Bills Payment API
  slug: getanchor-co-bills-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-bills-payment-api-openapi.yml
- filename: getanchor-co-counterparty-api-openapi.yml
  format: yaml
  label: Anchor Counter Party API
  slug: getanchor-co-counterparty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-counterparty-api-openapi.yml
- filename: getanchor-co-customers-api-openapi.yml
  format: yaml
  label: Anchor Customers API
  slug: getanchor-co-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-customers-api-openapi.yml
- filename: getanchor-co-events-api-openapi.yml
  format: yaml
  label: Anchor Events API
  slug: getanchor-co-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-events-api-openapi.yml
- filename: getanchor-co-fees-api-openapi.yml
  format: yaml
  label: Anchor Fees API
  slug: getanchor-co-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-fees-api-openapi.yml
- filename: getanchor-co-individual-customers-api-openapi.yml
  format: yaml
  label: Anchor Individual Customers API
  slug: getanchor-co-individual-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-individual-customers-api-openapi.yml
- filename: getanchor-co-payment-api-openapi.yml
  format: yaml
  label: Anchor Payment API
  slug: getanchor-co-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-payment-api-openapi.yml
- filename: getanchor-co-reports-api-openapi.yml
  format: yaml
  label: Anchor Reports API
  slug: getanchor-co-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-reports-api-openapi.yml
- filename: getanchor-co-statements-api-openapi.yml
  format: yaml
  label: Anchor Statements API
  slug: getanchor-co-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-statements-api-openapi.yml
- filename: getanchor-co-transactions-api-openapi.yml
  format: yaml
  label: Anchor Transactions API
  slug: getanchor-co-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-transactions-api-openapi.yml
- filename: getanchor-co-transfers-api-openapi.yml
  format: yaml
  label: Anchor Transfers API
  slug: getanchor-co-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-transfers-api-openapi.yml
- filename: getanchor-co-webhooks-api-openapi.yml
  format: yaml
  label: Anchor Webhooks API
  slug: getanchor-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-webhooks-api-openapi.yml
- filename: getanchor-co-sub-account-api-openapi.yml
  format: yaml
  label: Anchor Sub Account API
  slug: getanchor-co-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-sub-account-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Anchor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anchor secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Anchor
provider_slug: getanchor-co
scheme_count: 2
schemes:
- description: Primary credential. API keys are created in the Anchor Dashboard (Developers > API keys) with a label, an expiration date and selected permissions; keys are environment-specific (sandbox vs production).
  in: header
  name: ApiKeyAuth
  parameter: x-anchor-key
  sources:
  - openapi/getanchor-co-api-openapi.yml
  - https://docs.getanchor.co/docs/developer-onboarding-to-anchor-api
  type: apiKey
- bearerFormat: JWT
  description: Declared in the OpenAPI. The docs use a "Short-lived JWT used to authorize the sensitive-details request" (Authorization Bearer) for retrieving sensitive card details.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/getanchor-co-api-openapi.yml
  - https://docs.getanchor.co/docs/create-card
  type: http
slug: getanchor-co-authentication
source_filename: getanchor-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.getanchor.co/docs/developer-onboarding-to-anchor-api\ndocs: https://docs.getanchor.co/docs/developers\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-anchor-key\n  description: Primary credential. API keys are created in the Anchor Dashboard (Developers > API keys) with a label, an\n    expiration date and selected permissions; keys are environment-specific (sandbox vs production).\n  sources:\n  - openapi/getanchor-co-api-openapi.yml\n  - https://docs.getanchor.co/docs/developer-onboarding-to-anchor-api\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Declared in the OpenAPI. The docs use a \"Short-lived JWT used to authorize the sensitive-details request\"\n    (Authorization Bearer) for retrieving sensitive card details.\n  sources:\n  - openapi/getanchor-co-api-openapi.yml\n\
  \  - https://docs.getanchor.co/docs/create-card\nkey_management:\n  permissions: API keys carry permissions selected at creation time (no OAuth scopes).\n  expiration: An expiration date is selected when the key is created.\n  rotation: Docs recommend changing API keys periodically and deleting unneeded keys; never hardcode keys.\nwebhook_signing:\n  header: x-anchor-signature\n  algorithm: Base64(HMAC_SHA1(requestbody, key=\"webhook token\"))\n  docs: https://docs.getanchor.co/docs/verify-webhooks\n"
source_yaml_url: https://artifacts.apis.io/getanchor-co/authentication/getanchor-co-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Banking as a Service
- Embedded Finance
- Payments
- Card Issuing
- Virtual Accounts
- Lending
- KYC
- Fintech
- Nigeria
- Africa
---
