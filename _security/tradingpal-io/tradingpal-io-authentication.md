---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tradingpal-io-account-api-openapi.yml
  format: yaml
  label: TradingPal Account API
  slug: tradingpal-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-account-api-openapi.yml
- filename: tradingpal-io-demo-api-openapi.yml
  format: yaml
  label: TradingPal Demo API
  slug: tradingpal-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-demo-api-openapi.yml
- filename: tradingpal-io-docs-api-openapi.yml
  format: yaml
  label: TradingPal Docs API
  slug: tradingpal-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-docs-api-openapi.yml
- filename: tradingpal-io-families-api-openapi.yml
  format: yaml
  label: TradingPal Families API
  slug: tradingpal-io-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-families-api-openapi.yml
- filename: tradingpal-io-keys-api-openapi.yml
  format: yaml
  label: TradingPal Keys API
  slug: tradingpal-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-keys-api-openapi.yml
- filename: tradingpal-io-patterns-api-openapi.yml
  format: yaml
  label: TradingPal Patterns API
  slug: tradingpal-io-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-patterns-api-openapi.yml
- filename: tradingpal-io-scan-api-openapi.yml
  format: yaml
  label: TradingPal Scan API
  slug: tradingpal-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-scan-api-openapi.yml
- filename: tradingpal-io-tickers-api-openapi.yml
  format: yaml
  label: TradingPal Tickers API
  slug: tradingpal-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-tickers-api-openapi.yml
auth_types: []
description: 'TradingPal supports two authentication methods: a browser‑based sign‑in that returns a bearer token, and a static API key. Both are sent in the HTTP Authorization header as a Bearer token.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TradingPal Authentication
name_suffix: Authentication
oauth_flows: []
overview: TradingPal declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TradingPal
provider_slug: tradingpal-io
scheme_count: 2
schemes:
- evidence: 'Header Copy Authorization: Bearer tp_live_…'
  header: Authorization
  how_to_obtain: Create a key on the API Keys page; the full key is shown once and then stored. For browser sign‑in, the first request receives a 401, opens a browser for the user to sign in and approve, and the host receives a token it refreshes automatically.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'Header Copy Authorization: Bearer tp_live_…'
  header: Authorization
  how_to_obtain: Create a key on the API Keys page; the full key is shown once and then stored.
  location: header
  name: Authorization
  type: apiKey
slug: tradingpal-io-authentication
source_filename: tradingpal-io-authentication.yml
source_heading: Authentication Profile
source_url: https://tradingpal.io/developers/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tradingpal.io/developers/authentication\nsources:\n- https://tradingpal.io/developers/authentication\n- https://tradingpal.io/developers/keys\n- https://tradingpal.io/developers/reference/chart-link\n- https://tradingpal.io/developers/quickstart\ndescription: 'TradingPal supports two authentication methods: a browser‑based sign‑in that returns a bearer token, and a static API key. Both\n  are sent in the HTTP Authorization header as a Bearer token.'\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Header Copy Authorization: Bearer tp_live_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on the API Keys page; the full key is shown once and then stored. For browser sign‑in, the first request receives\n    a 401, opens a browser for the user to sign in and approve, and the host receives a token it refreshes automatically.\n-\
  \ type: apiKey\n  name: Authorization\n  evidence: 'Header Copy Authorization: Bearer tp_live_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on the API Keys page; the full key is shown once and then stored.\ndocs: https://tradingpal.io/developers/authentication\n"
source_yaml_url: https://artifacts.apis.io/tradingpal-io/authentication/tradingpal-io-authentication.yml
summary_line: 2 schemes
tags:
- Finance
- Stock Market
- Cryptocurrency
- Trading Tools
- Breakout Scanner
---
