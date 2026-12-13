---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qrflow-codes-account-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Account API
  slug: qrflow-codes-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-account-api-openapi.yml
- filename: qrflow-codes-analytics-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Analytics API
  slug: qrflow-codes-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-analytics-api-openapi.yml
- filename: qrflow-codes-catalog-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Catalog API
  slug: qrflow-codes-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-catalog-api-openapi.yml
- filename: qrflow-codes-codes-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Codes API
  slug: qrflow-codes-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-codes-api-openapi.yml
- filename: qrflow-codes-domains-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Domains API
  slug: qrflow-codes-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-domains-api-openapi.yml
- filename: qrflow-codes-products-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Products API
  slug: qrflow-codes-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-products-api-openapi.yml
- filename: qrflow-codes-webhooks-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Webhooks API
  slug: qrflow-codes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: QRFLOW.codes Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: QRFLOW.codes secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: QRFLOW.codes
provider_slug: qrflow-codes
scheme_count: 2
schemes:
- description: A Business API key (qrf_live_…) or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/qrflow-codes-openapi.yml
  type: http
- flows:
  - authorizationUrl: https://qrflow.codes/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://qrflow.codes/api/oauth/token
  name: oauth2
  sources:
  - openapi/qrflow-codes-openapi.yml
  type: oauth2
slug: qrflow-codes-authentication
source_filename: qrflow-codes-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qrflow-codes-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A Business API key (qrf_live_…) or an OAuth access token.\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://qrflow.codes/oauth/authorize\n    tokenUrl: https://qrflow.codes/api/oauth/token\n    scopes: 6\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qrflow-codes/authentication/qrflow-codes-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- QR Codes
- Dynamic QR
- Software-as-a-Service
---
