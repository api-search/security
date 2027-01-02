---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: cryptocoinstat-io-addresses-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Addresses API
  slug: cryptocoinstat-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-addresses-api-openapi.yml
- filename: cryptocoinstat-io-categories-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Categories API
  slug: cryptocoinstat-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-categories-api-openapi.yml
- filename: cryptocoinstat-io-contracts-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Contracts API
  slug: cryptocoinstat-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-contracts-api-openapi.yml
- filename: cryptocoinstat-io-exchanges-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Exchanges API
  slug: cryptocoinstat-io-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-exchanges-api-openapi.yml
- filename: cryptocoinstat-io-lists-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Lists API
  slug: cryptocoinstat-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-lists-api-openapi.yml
- filename: cryptocoinstat-io-market-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Market API
  slug: cryptocoinstat-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-market-api-openapi.yml
- filename: cryptocoinstat-io-signals-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Signals API
  slug: cryptocoinstat-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-signals-api-openapi.yml
- filename: cryptocoinstat-io-tokens-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Tokens API
  slug: cryptocoinstat-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-tokens-api-openapi.yml
- filename: cryptocoinstat-io-watchlist-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Watchlist API
  slug: cryptocoinstat-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-watchlist-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CryptoCoinStat Authentication
name_suffix: Authentication
oauth_flows: []
overview: CryptoCoinStat secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CryptoCoinStat
provider_slug: cryptocoinstat-io
scheme_count: 2
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/cryptocoinstat-io-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/cryptocoinstat-io-openapi.yml
  type: apiKey
slug: cryptocoinstat-io-authentication
source_filename: cryptocoinstat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cryptocoinstat.io/en/developers\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/cryptocoinstat-io-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/cryptocoinstat-io-openapi.yml\ndocs: https://cryptocoinstat.io/en/developers\nnotes:\n- 'Every endpoint needs a key, sent in a header: Authorization: Bearer <key>, or X-API-Key:\n  <key>. A key in the URL is refused.'\n- Keys are made in the account page (https://cryptocoinstat.io/en/account), signing\n  in with a passkey or GitHub.\n- The MCP server https://cryptocoinstat.io/mcp works without a key within per-address\n  limits; an optional bearer data key lifts limits and adds data_* tools; /mcp/admin\n  needs an admin key.\n"
source_yaml_url: https://artifacts.apis.io/cryptocoinstat-io/authentication/cryptocoinstat-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Cryptocurrency
- Market Data
- Blockchain
- On-Chain Analytics
- MCP
- Tokens
---
