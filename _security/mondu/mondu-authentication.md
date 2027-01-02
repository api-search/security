---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: mondu-buyers-api-openapi.yml
  format: yaml
  label: Mondu Buyers API
  slug: mondu-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-buyers-api-openapi.yml
- filename: mondu-factoring-api-openapi.yml
  format: yaml
  label: Mondu Factoring API
  slug: mondu-factoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-factoring-api-openapi.yml
- filename: mondu-invoices-api-openapi.yml
  format: yaml
  label: Mondu Invoices API
  slug: mondu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-invoices-api-openapi.yml
- filename: mondu-orders-api-openapi.yml
  format: yaml
  label: Mondu Orders API
  slug: mondu-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-orders-api-openapi.yml
- filename: mondu-payouts-api-openapi.yml
  format: yaml
  label: Mondu Payouts API
  slug: mondu-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-payouts-api-openapi.yml
- filename: mondu-sellers-api-openapi.yml
  format: yaml
  label: Mondu Sellers API
  slug: mondu-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-sellers-api-openapi.yml
- filename: mondu-trade-account-api-openapi.yml
  format: yaml
  label: Mondu Trade account API
  slug: mondu-trade-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-trade-account-api-openapi.yml
- filename: mondu-webhooks-api-openapi.yml
  format: yaml
  label: Mondu Webhooks API
  slug: mondu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-webhooks-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Mondu Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Mondu secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Mondu
provider_slug: mondu
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: Api-Token
  sources:
  - openapi/mondu-api-v1-api-openapi.yml
  type: apiKey
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: /api/v1/oauth/token
  name: oAuth2ClientCredentials
  sources:
  - openapi/mondu-api-v1-api-openapi.yml
  type: oauth2
slug: mondu-authentication
source_filename: mondu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/mondu-api-v1-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Api-Token\n  sources:\n  - openapi/mondu-api-v1-api-openapi.yml\n- name: oAuth2ClientCredentials\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /api/v1/oauth/token\n    scopes: 0\n  sources:\n  - openapi/mondu-api-v1-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/mondu/authentication/mondu-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
---
