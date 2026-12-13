---
anonymous_access: false
api_key_in: []
api_specs:
- filename: metastreams-discovery-api-openapi.yml
  format: yaml
  label: Metastreams Discovery API
  slug: metastreams-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-discovery-api-openapi.yml
- filename: metastreams-ohlcv-api-openapi.yml
  format: yaml
  label: Metastreams Ohlcv API
  slug: metastreams-ohlcv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-ohlcv-api-openapi.yml
- filename: metastreams-prices-api-openapi.yml
  format: yaml
  label: Metastreams Prices API
  slug: metastreams-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-prices-api-openapi.yml
- filename: metastreams-search-api-openapi.yml
  format: yaml
  label: Metastreams Search API
  slug: metastreams-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-search-api-openapi.yml
- filename: metastreams-sessiontokens-api-openapi.yml
  format: yaml
  label: Metastreams Session Tokens API
  slug: metastreams-sessiontokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-sessiontokens-api-openapi.yml
- filename: metastreams-stream-api-openapi.yml
  format: yaml
  label: Metastreams Stream API
  slug: metastreams-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-stream-api-openapi.yml
- filename: metastreams-tokens-api-openapi.yml
  format: yaml
  label: Metastreams Tokens API
  slug: metastreams-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-tokens-api-openapi.yml
- filename: metastreams-trades-api-openapi.yml
  format: yaml
  label: Metastreams Trades API
  slug: metastreams-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-trades-api-openapi.yml
- filename: metastreams-trending-api-openapi.yml
  format: yaml
  label: Metastreams Trending API
  slug: metastreams-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-trending-api-openapi.yml
- filename: metastreams-wallets-api-openapi.yml
  format: yaml
  label: Metastreams Wallets API
  slug: metastreams-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-wallets-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Metastreams Authentication
name_suffix: Authentication
oauth_flows: []
overview: Metastreams declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Metastreams
provider_slug: metastreams
scheme_count: 1
schemes:
- evidence: Every request under `/v1` must include a credential as a bearer token in the `Authorization` header.
  header: Authorization
  how_to_obtain: Contact support at the key request URL to obtain an API key; the key is then used as the bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: metastreams-authentication
source_filename: metastreams-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.metastreams.io/get-started/api-keys.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.metastreams.io/get-started/api-keys.md\nsources:\n- https://docs.metastreams.io/get-started/api-keys.md\n- https://docs.metastreams.io/get-started/authentication.md\n- https://docs.metastreams.io/recipes/token-page.md\n- https://docs.metastreams.io/reference/rest/token-details.md\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request under `/v1` must include a credential as a bearer token in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Contact support at the key request URL to obtain an API key; the key is then used as the bearer token.\ndocs: https://docs.metastreams.io/get-started/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/metastreams/authentication/metastreams-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Real-Time Data
- Market Data
---
