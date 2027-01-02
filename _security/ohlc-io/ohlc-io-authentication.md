---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ohlc-io-analytics-api-openapi.yml
  format: yaml
  label: OHLC.io Analytics API
  slug: ohlc-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-analytics-api-openapi.yml
- filename: ohlc-io-company-data-api-openapi.yml
  format: yaml
  label: OHLC.io Company data API
  slug: ohlc-io-company-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-company-data-api-openapi.yml
- filename: ohlc-io-company-events-api-openapi.yml
  format: yaml
  label: OHLC.io Company events API
  slug: ohlc-io-company-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-company-events-api-openapi.yml
- filename: ohlc-io-delivery-api-openapi.yml
  format: yaml
  label: OHLC.io Delivery API
  slug: ohlc-io-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-delivery-api-openapi.yml
- filename: ohlc-io-economics-api-openapi.yml
  format: yaml
  label: OHLC.io Economics API
  slug: ohlc-io-economics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-economics-api-openapi.yml
- filename: ohlc-io-financials-api-openapi.yml
  format: yaml
  label: OHLC.io Financials API
  slug: ohlc-io-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-financials-api-openapi.yml
- filename: ohlc-io-funds-and-indices-api-openapi.yml
  format: yaml
  label: OHLC.io Funds and indices API
  slug: ohlc-io-funds-and-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-funds-and-indices-api-openapi.yml
- filename: ohlc-io-market-prices-api-openapi.yml
  format: yaml
  label: OHLC.io Market prices API
  slug: ohlc-io-market-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-market-prices-api-openapi.yml
- filename: ohlc-io-news-and-sentiment-api-openapi.yml
  format: yaml
  label: OHLC.io News and sentiment API
  slug: ohlc-io-news-and-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-news-and-sentiment-api-openapi.yml
- filename: ohlc-io-options-api-openapi.yml
  format: yaml
  label: OHLC.io Options API
  slug: ohlc-io-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-options-api-openapi.yml
- filename: ohlc-io-ownership-and-trading-api-openapi.yml
  format: yaml
  label: OHLC.io Ownership and trading API
  slug: ohlc-io-ownership-and-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-ownership-and-trading-api-openapi.yml
- filename: ohlc-io-reference-data-api-openapi.yml
  format: yaml
  label: OHLC.io Reference data API
  slug: ohlc-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-reference-data-api-openapi.yml
- filename: ohlc-io-specialist-data-api-openapi.yml
  format: yaml
  label: OHLC.io Specialist data API
  slug: ohlc-io-specialist-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-specialist-data-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OHLC.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: OHLC.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OHLC.io
provider_slug: ohlc-io
scheme_count: 2
schemes:
- alternate: api_key query parameter on GET requests from tools that cannot set headers; the header wins when both are sent
  bearerFormat: OHLC API key
  description: 'Send Authorization: Bearer YOUR_API_KEY. Clients that cannot set headers, such as spreadsheet web functions, may instead send the api_key query parameter on GET requests without an Origin header; the header wins when both are sent.'
  header: Authorization
  in: header
  name: apiKey
  notes:
  - All documented /v2/* operations require an API key; OPTIONS preflight is unauthenticated.
  - Browser access requires an explicitly browser-enabled key and an allowed origin.
  - Rotation supports a configured overlap deadline.
  - A missing or invalid API key returns 401; insufficient scope or network permission returns 403.
  scheme: bearer
  sources:
  - openapi/ohlc-io-openapi.yml
  - openapi/ohlc-io-v1-openapi.yml
  type: http
- applies_to: https://api.ohlc.io/mcp
  dynamic_client_registration: https://api.ohlc.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://ohlc.io/oauth/authorize
      scopes:
        mcp:use: Use the OHLC MCP server
      tokenUrl: https://api.ohlc.io/oauth/token
  name: mcp-oauth
  pkce: S256
  source: https://ohlc.io/.well-known/oauth-authorization-server
  token_lifetimes: MCP access tokens expire after one hour and refresh tokens after 30 days (https://ohlc.io/privacy)
  type: oauth2
slug: ohlc-io-authentication
source_filename: ohlc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ohlc.io/docs/authentication\n- openapi/ohlc-io-openapi.yml\n- https://ohlc.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: OHLC API key\n  description: 'Send Authorization: Bearer YOUR_API_KEY. Clients that cannot set headers, such as spreadsheet web functions, may instead send the api_key query parameter on GET requests without an Origin header; the header wins when both are sent.'\n  sources:\n  - openapi/ohlc-io-openapi.yml\n  - openapi/ohlc-io-v1-openapi.yml\n  in: header\n  header: Authorization\n  alternate: api_key query parameter on GET requests from tools that cannot set headers; the header wins when both are sent\n  notes:\n  - All documented /v2/* operations require an API key; OPTIONS preflight is unauthenticated.\n  - Browser access requires an explicitly browser-enabled key and an allowed origin.\n\
  \  - Rotation supports a configured overlap deadline.\n  - A missing or invalid API key returns 401; insufficient scope or network permission returns 403.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://api.ohlc.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://ohlc.io/oauth/authorize\n      tokenUrl: https://api.ohlc.io/oauth/token\n      scopes:\n        mcp:use: Use the OHLC MCP server\n  pkce: S256\n  dynamic_client_registration: https://api.ohlc.io/oauth/register\n  token_lifetimes: MCP access tokens expire after one hour and refresh tokens after 30 days (https://ohlc.io/privacy)\n  source: https://ohlc.io/.well-known/oauth-authorization-server\ndocs: https://ohlc.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/ohlc-io/authentication/ohlc-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Market Data
- Stock Market Data
- Financial Data
- Fundamentals
- SEC Filings
- MCP
- Fintech
---
