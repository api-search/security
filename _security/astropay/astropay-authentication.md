---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: AstroPay Authentication
name_suffix: Authentication
oauth_flows: []
overview: AstroPay secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AstroPay
provider_slug: astropay
scheme_count: 2
schemes:
- bearerFormat: OAuth 2.0
  description: 'OAuth 2.0 authentication using an Access Token is available for

    registered partners only. Try It! does not support the full HiBob OAuth

    flow. You can follow <a href="https://apidocs.hibob.com/reference/oauth-20"

    target="_blank" rel="noopener noreferrer">these steps</a> to complete the

    OAuth 2.0 flow in Postman and then paste the token here.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/astropay-applicant-api-openapi.yml
  - openapi/astropay-attendance-api-openapi.yml
  - openapi/astropay-bob-hiring-api-openapi.yml
  - openapi/astropay-bob-hiring-partners-api-openapi.yml
  - openapi/astropay-bob-learning-api-openapi.yml
  - openapi/astropay-docs-api-openapi.yml
  - openapi/astropay-employee-data-api-openapi.yml
  - openapi/astropay-employer-api-openapi.yml
  - openapi/astropay-goals-api-openapi.yml
  - openapi/astropay-job-catalog-api-openapi.yml
  - openapi/astropay-reports-api-openapi.yml
  - openapi/astropay-retirement-partners-api-openapi.yml
  - openapi/astropay-skills-api-openapi.yml
  - openapi/astropay-tasks-api-openapi.yml
  - openapi/astropay-time-off-api-openapi.yml
  - openapi/astropay-workforce-planning-api-openapi.yml
  type: http
- description: Basic HTTP authentication using service user credentials
  name: basic
  scheme: basic
  sources:
  - openapi/astropay-attendance-api-openapi.yml
  - openapi/astropay-bob-hiring-api-openapi.yml
  - openapi/astropay-bob-learning-api-openapi.yml
  - openapi/astropay-docs-api-openapi.yml
  - openapi/astropay-employee-data-api-openapi.yml
  - openapi/astropay-employer-api-openapi.yml
  - openapi/astropay-goals-api-openapi.yml
  - openapi/astropay-job-catalog-api-openapi.yml
  - openapi/astropay-reports-api-openapi.yml
  - openapi/astropay-skills-api-openapi.yml
  - openapi/astropay-tasks-api-openapi.yml
  - openapi/astropay-time-off-api-openapi.yml
  - openapi/astropay-workforce-planning-api-openapi.yml
  type: http
slug: astropay-authentication
source_filename: astropay-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/astropay-applicant-api-openapi.yml, openapi/astropay-attendance-api-openapi.yml,\n  openapi/astropay-bob-hiring-api-openapi.yml, openapi/astropay-bob-hiring-partners-api-openapi.yml,\n  openapi/astropay-bob-learning-api-openapi.yml, openapi/astropay-docs-api-openapi.yml, openapi/astropay-employee-data-api-openapi.yml,\n  openapi/astropay-employer-api-openapi.yml, openapi/astropay-goals-api-openapi.yml, openapi/astropay-job-catalog-api-openapi.yml,\n  openapi/astropay-reports-api-openapi.yml, openapi/astropay-retirement-partners-api-openapi.yml\n  ...\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: OAuth 2.0\n  description: |-\n    OAuth 2.0 authentication using an Access Token is available for\n    registered partners only. Try It! does not support the full HiBob OAuth\n    flow. You can follow <a href=\"https://apidocs.hibob.com/reference/oauth-20\"\n    target=\"\
  _blank\" rel=\"noopener noreferrer\">these steps</a> to complete the\n    OAuth 2.0 flow in Postman and then paste the token here.\n  sources:\n  - openapi/astropay-applicant-api-openapi.yml\n  - openapi/astropay-attendance-api-openapi.yml\n  - openapi/astropay-bob-hiring-api-openapi.yml\n  - openapi/astropay-bob-hiring-partners-api-openapi.yml\n  - openapi/astropay-bob-learning-api-openapi.yml\n  - openapi/astropay-docs-api-openapi.yml\n  - openapi/astropay-employee-data-api-openapi.yml\n  - openapi/astropay-employer-api-openapi.yml\n  - openapi/astropay-goals-api-openapi.yml\n  - openapi/astropay-job-catalog-api-openapi.yml\n  - openapi/astropay-reports-api-openapi.yml\n  - openapi/astropay-retirement-partners-api-openapi.yml\n  - openapi/astropay-skills-api-openapi.yml\n  - openapi/astropay-tasks-api-openapi.yml\n  - openapi/astropay-time-off-api-openapi.yml\n  - openapi/astropay-workforce-planning-api-openapi.yml\n- name: basic\n  type: http\n  scheme: basic\n  description: Basic HTTP\
  \ authentication using service user credentials\n  sources:\n  - openapi/astropay-attendance-api-openapi.yml\n  - openapi/astropay-bob-hiring-api-openapi.yml\n  - openapi/astropay-bob-learning-api-openapi.yml\n  - openapi/astropay-docs-api-openapi.yml\n  - openapi/astropay-employee-data-api-openapi.yml\n  - openapi/astropay-employer-api-openapi.yml\n  - openapi/astropay-goals-api-openapi.yml\n  - openapi/astropay-job-catalog-api-openapi.yml\n  - openapi/astropay-reports-api-openapi.yml\n  - openapi/astropay-skills-api-openapi.yml\n  - openapi/astropay-tasks-api-openapi.yml\n  - openapi/astropay-time-off-api-openapi.yml\n  - openapi/astropay-workforce-planning-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/astropay/authentication/astropay-authentication.yml
summary_line: http · 2 schemes
tags:
- Payments
- Payment Processing
- Payouts
- Wallets
- Digital Wallet
- Multi-Currency
- Cards
- Card Issuing
- Pix
- Latin America
- Brazil
- Argentina
- Mexico
- Chile
- Peru
- Colombia
- Uruguay
- Fintech
- Foreign Exchange
- Cross-Border Payments
- Checkout
- QR Payments
- Tokenization
- Embedded Finance
- Money Transfer
- Remittances
- Gaming Payments
- Marketplace Payments
- Payroll
---
