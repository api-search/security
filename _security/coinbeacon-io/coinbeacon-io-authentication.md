---
anonymous_access: false
api_key_in: []
api_specs:
- filename: coinbeacon-io-candles-and-quotes-api-openapi.yml
  format: yaml
  label: CoinBeacon Candles and quotes API
  slug: coinbeacon-io-candles-and-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-candles-and-quotes-api-openapi.yml
- filename: coinbeacon-io-funding-api-openapi.yml
  format: yaml
  label: CoinBeacon Funding API
  slug: coinbeacon-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-funding-api-openapi.yml
- filename: coinbeacon-io-indicator-history-api-openapi.yml
  format: yaml
  label: CoinBeacon Indicator History API
  slug: coinbeacon-io-indicator-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-indicator-history-api-openapi.yml
- filename: coinbeacon-io-liquidations-api-openapi.yml
  format: yaml
  label: CoinBeacon Liquidations API
  slug: coinbeacon-io-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-liquidations-api-openapi.yml
- filename: coinbeacon-io-market-api-openapi.yml
  format: yaml
  label: CoinBeacon Market API
  slug: coinbeacon-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-market-api-openapi.yml
- filename: coinbeacon-io-market-cap-api-openapi.yml
  format: yaml
  label: CoinBeacon Market cap API
  slug: coinbeacon-io-market-cap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-market-cap-api-openapi.yml
- filename: coinbeacon-io-open-interest-api-openapi.yml
  format: yaml
  label: CoinBeacon Open interest API
  slug: coinbeacon-io-open-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-open-interest-api-openapi.yml
- filename: coinbeacon-io-price-action-api-openapi.yml
  format: yaml
  label: CoinBeacon Price action API
  slug: coinbeacon-io-price-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-price-action-api-openapi.yml
- filename: coinbeacon-io-reference-data-api-openapi.yml
  format: yaml
  label: CoinBeacon Reference data API
  slug: coinbeacon-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-reference-data-api-openapi.yml
- filename: coinbeacon-io-screener-api-openapi.yml
  format: yaml
  label: CoinBeacon Screener API
  slug: coinbeacon-io-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-screener-api-openapi.yml
- filename: coinbeacon-io-smart-setups-api-openapi.yml
  format: yaml
  label: CoinBeacon Smart Setups API
  slug: coinbeacon-io-smart-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-smart-setups-api-openapi.yml
- filename: coinbeacon-io-trend-scanner-api-openapi.yml
  format: yaml
  label: CoinBeacon Trend Scanner API
  slug: coinbeacon-io-trend-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-trend-scanner-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CoinBeacon Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoinBeacon declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CoinBeacon
provider_slug: coinbeacon-io
scheme_count: 3
schemes:
- header: X-API-Key
  in: header
  key_prefix: cb_live_
  name: ApiKey
  surface: REST API and MCP
  type: apiKey
- description: 'Authorization: Bearer cb_live_… accepted as an alternative'
  name: Bearer
  scheme: bearer
  surface: REST API and MCP
  type: http
- flow: authorization_code with PKCE S256
  metadata: https://api.coinbeacon.io/.well-known/oauth-authorization-server
  name: OAuth
  surface: MCP server only (ChatGPT, Claude, Grok sign-in)
  type: oauth2
slug: coinbeacon-io-authentication
source_filename: coinbeacon-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CoinBeacon authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://coinbeacon.io/docs/api#authentication\ndocs: https://coinbeacon.io/docs/api#authentication\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_prefix: cb_live_\n  surface: REST API and MCP\n- name: Bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer cb_live_… accepted as an alternative'\n  surface: REST API and MCP\n- name: OAuth\n  type: oauth2\n  flow: authorization_code with PKCE S256\n  surface: MCP server only (ChatGPT, Claude, Grok sign-in)\n  metadata: https://api.coinbeacon.io/.well-known/oauth-authorization-server\nkey_management: Create a key on the API page in the app (verified email). The full key is shown once. Revocation takes effect on the next request.\nserver_side_only: true\n"
source_yaml_url: https://artifacts.apis.io/coinbeacon-io/authentication/coinbeacon-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Market Data
- Funding Rates
- Liquidations
- Open Interest
- Alerts
- MCP
- Trading Tools
---
