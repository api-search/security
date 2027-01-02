---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fundspecdata-io-account-api-openapi.yml
  format: yaml
  label: FundSpec Data Account API
  slug: fundspecdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-account-api-openapi.yml
- filename: fundspecdata-io-billing-api-openapi.yml
  format: yaml
  label: FundSpec Data Billing API
  slug: fundspecdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-billing-api-openapi.yml
- filename: fundspecdata-io-bulk-api-openapi.yml
  format: yaml
  label: FundSpec Data Bulk API
  slug: fundspecdata-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-bulk-api-openapi.yml
- filename: fundspecdata-io-contact-api-openapi.yml
  format: yaml
  label: FundSpec Data Contact API
  slug: fundspecdata-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-contact-api-openapi.yml
- filename: fundspecdata-io-explore-api-openapi.yml
  format: yaml
  label: FundSpec Data Explore API
  slug: fundspecdata-io-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-explore-api-openapi.yml
- filename: fundspecdata-io-fair-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Fair Value API
  slug: fundspecdata-io-fair-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fair-value-api-openapi.yml
- filename: fundspecdata-io-fundamentals-api-openapi.yml
  format: yaml
  label: FundSpec Data Fundamentals API
  slug: fundspecdata-io-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fundamentals-api-openapi.yml
- filename: fundspecdata-io-keys-api-openapi.yml
  format: yaml
  label: FundSpec Data Keys API
  slug: fundspecdata-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-keys-api-openapi.yml
- filename: fundspecdata-io-metrics-api-openapi.yml
  format: yaml
  label: FundSpec Data Metrics API
  slug: fundspecdata-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-metrics-api-openapi.yml
- filename: fundspecdata-io-momentum-api-openapi.yml
  format: yaml
  label: FundSpec Data Momentum API
  slug: fundspecdata-io-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-momentum-api-openapi.yml
- filename: fundspecdata-io-relative-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Relative Value API
  slug: fundspecdata-io-relative-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-relative-value-api-openapi.yml
- filename: fundspecdata-io-status-api-openapi.yml
  format: yaml
  label: FundSpec Data Status API
  slug: fundspecdata-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-status-api-openapi.yml
- filename: fundspecdata-io-technicals-api-openapi.yml
  format: yaml
  label: FundSpec Data Technicals API
  slug: fundspecdata-io-technicals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-technicals-api-openapi.yml
- filename: fundspecdata-io-tickers-api-openapi.yml
  format: yaml
  label: FundSpec Data Tickers API
  slug: fundspecdata-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-tickers-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FundSpec Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: FundSpec Data secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FundSpec Data
provider_slug: fundspecdata-io
scheme_count: 2
schemes:
- bearerFormat: fsd_live_...
  description: Send your key in the Authorization header as a bearer token. Keys are shown once when created, stored hashed, and can be revoked and reissued from the dashboard at any time. Requests without a valid key receive 401.
  name: bearer
  scheme: bearer
  sources:
  - openapi/fundspecdata-io-openapi.yml
  - https://fundspecdata.io/docs
  type: http
- applies_to: https://fundspecdata.io/mcp
  client_id_metadata_document_supported: true
  dynamic_registration: https://fundspecdata.io/v3/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://fundspecdata.io/v3/oauth/authorize
      pkce: S256
      scopes:
      - fundspecdata:read
      - offline_access
      tokenUrl: https://fundspecdata.io/v3/oauth/token
  name: mcp-oauth
  sources:
  - https://fundspecdata.io/.well-known/oauth-authorization-server
  - https://fundspecdata.io/.well-known/oauth-protected-resource
  type: oauth2
slug: fundspecdata-io-authentication
source_filename: fundspecdata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: FundSpec Data authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://fundspecdata.io/docs#authentication\ndocs: https://fundspecdata.io/docs\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: fsd_live_...\n  description: Send your key in the Authorization header as a bearer token. Keys are shown once when created, stored hashed, and can be revoked and reissued from the dashboard at any time. Requests without a valid key receive 401.\n  sources:\n  - openapi/fundspecdata-io-openapi.yml\n  - https://fundspecdata.io/docs\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://fundspecdata.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://fundspecdata.io/v3/oauth/authorize\n      tokenUrl: https://fundspecdata.io/v3/oauth/token\n      pkce: S256\n      scopes:\n      - fundspecdata:read\n      - offline_access\n  dynamic_registration: https://fundspecdata.io/v3/oauth/register\n\
  \  client_id_metadata_document_supported: true\n  sources:\n  - https://fundspecdata.io/.well-known/oauth-authorization-server\n  - https://fundspecdata.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/fundspecdata-io/authentication/fundspecdata-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Financial Data
- Market Data
- Stocks
- Fundamentals
- Valuation
- SEC Filings
- MCP
- Fintech
---
