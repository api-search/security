---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tarabut-access-token-api-openapi.yml
  format: yaml
  label: Tarabut Access Token API
  slug: tarabut-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-access-token-api-openapi.yml
- filename: tarabut-balance-insights-api-openapi.yml
  format: yaml
  label: Tarabut Balance Insights API
  slug: tarabut-balance-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-balance-insights-api-openapi.yml
- filename: tarabut-categorisation-api-openapi.yml
  format: yaml
  label: Tarabut Categorisation API
  slug: tarabut-categorisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-categorisation-api-openapi.yml
- filename: tarabut-connect-api-openapi.yml
  format: yaml
  label: Tarabut Connect API
  slug: tarabut-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-connect-api-openapi.yml
- filename: tarabut-default-api-openapi.yml
  format: yaml
  label: Tarabut Default API
  slug: tarabut-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-default-api-openapi.yml
- filename: tarabut-income-insights-api-openapi.yml
  format: yaml
  label: Tarabut Income Insights API
  slug: tarabut-income-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-income-insights-api-openapi.yml
- filename: tarabut-risk-api-openapi.yml
  format: yaml
  label: Tarabut Risk API
  slug: tarabut-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-risk-api-openapi.yml
- filename: tarabut-salary-check-api-openapi.yml
  format: yaml
  label: Tarabut Salary Check API
  slug: tarabut-salary-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-salary-check-api-openapi.yml
- filename: tarabut-spending-insights-api-openapi.yml
  format: yaml
  label: Tarabut Spending Insights API
  slug: tarabut-spending-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-spending-insights-api-openapi.yml
- filename: tarabut-transaction-insights-api-openapi.yml
  format: yaml
  label: Tarabut Transaction Insights API
  slug: tarabut-transaction-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-transaction-insights-api-openapi.yml
- filename: tarabut-verification-api-openapi.yml
  format: yaml
  label: Tarabut Verification API
  slug: tarabut-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-verification-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tarabut Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tarabut secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tarabut
provider_slug: tarabut
scheme_count: 1
schemes:
- description: Your access token generated from the [Create Access Token](https://docs.tarabut.com/v2.0/reference/createaccesstokenv2) endpoint, the access token will contain `X-TG-CustomerUserId` that was added when the token was generated
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tarabut-account-verification-api-openapi.yml
  - openapi/tarabut-balance-insights-api-openapi.yml
  - openapi/tarabut-categorisation-api-openapi.yml
  - openapi/tarabut-connect-api-openapi.yml
  - openapi/tarabut-connect-revoke-consent-api-openapi.yml
  - openapi/tarabut-income-insights-api-openapi.yml
  - openapi/tarabut-risk-api-openapi.yml
  - openapi/tarabut-salary-check-api-openapi.yml
  - openapi/tarabut-saudi-arabia-api-openapi.yml
  - openapi/tarabut-spending-insights-api-openapi.yml
  - openapi/tarabut-transaction-insight-api-openapi.yml
  type: http
slug: tarabut-authentication
source_filename: tarabut-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/tarabut-account-verification-api-openapi.yml, openapi/tarabut-balance-insights-api-openapi.yml,\n  openapi/tarabut-categorisation-api-openapi.yml, openapi/tarabut-connect-api-openapi.yml, openapi/tarabut-connect-revoke-consent-api-openapi.yml,\n  openapi/tarabut-income-insights-api-openapi.yml, openapi/tarabut-risk-api-openapi.yml, openapi/tarabut-salary-check-api-openapi.yml,\n  openapi/tarabut-saudi-arabia-api-openapi.yml, openapi/tarabut-spending-insights-api-openapi.yml,\n  openapi/tarabut-transaction-insight-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your access token generated from the [Create Access Token](https://docs.tarabut.com/v2.0/reference/createaccesstokenv2)\n    endpoint, the access token will contain `X-TG-CustomerUserId` that was added when the token\n    was generated\n  sources:\n  - openapi/tarabut-account-verification-api-openapi.yml\n\
  \  - openapi/tarabut-balance-insights-api-openapi.yml\n  - openapi/tarabut-categorisation-api-openapi.yml\n  - openapi/tarabut-connect-api-openapi.yml\n  - openapi/tarabut-connect-revoke-consent-api-openapi.yml\n  - openapi/tarabut-income-insights-api-openapi.yml\n  - openapi/tarabut-risk-api-openapi.yml\n  - openapi/tarabut-salary-check-api-openapi.yml\n  - openapi/tarabut-saudi-arabia-api-openapi.yml\n  - openapi/tarabut-spending-insights-api-openapi.yml\n  - openapi/tarabut-transaction-insight-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tarabut/authentication/tarabut-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
