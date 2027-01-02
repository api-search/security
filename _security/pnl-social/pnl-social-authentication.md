---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pnl-social-calls-api-openapi.yml
  format: yaml
  label: PNL Calls API
  slug: pnl-social-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-calls-api-openapi.yml
- filename: pnl-social-candles-api-openapi.yml
  format: yaml
  label: PNL Candles API
  slug: pnl-social-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-candles-api-openapi.yml
- filename: pnl-social-clans-api-openapi.yml
  format: yaml
  label: PNL Clans API
  slug: pnl-social-clans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-clans-api-openapi.yml
- filename: pnl-social-hyperliquid-api-openapi.yml
  format: yaml
  label: PNL Hyperliquid API
  slug: pnl-social-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-hyperliquid-api-openapi.yml
- filename: pnl-social-launches-api-openapi.yml
  format: yaml
  label: PNL Launches API
  slug: pnl-social-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-launches-api-openapi.yml
- filename: pnl-social-launchpads-api-openapi.yml
  format: yaml
  label: PNL Launchpads API
  slug: pnl-social-launchpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-launchpads-api-openapi.yml
- filename: pnl-social-memecoins-api-openapi.yml
  format: yaml
  label: PNL Memecoins API
  slug: pnl-social-memecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-memecoins-api-openapi.yml
- filename: pnl-social-mindshare-api-openapi.yml
  format: yaml
  label: PNL Mindshare API
  slug: pnl-social-mindshare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-mindshare-api-openapi.yml
- filename: pnl-social-perps-api-openapi.yml
  format: yaml
  label: PNL Perps API
  slug: pnl-social-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-perps-api-openapi.yml
- filename: pnl-social-prices-api-openapi.yml
  format: yaml
  label: PNL Prices API
  slug: pnl-social-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-prices-api-openapi.yml
- filename: pnl-social-solana-api-openapi.yml
  format: yaml
  label: PNL Solana API
  slug: pnl-social-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-solana-api-openapi.yml
- filename: pnl-social-theses-api-openapi.yml
  format: yaml
  label: PNL Theses API
  slug: pnl-social-theses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-theses-api-openapi.yml
- filename: pnl-social-traders-api-openapi.yml
  format: yaml
  label: PNL Traders API
  slug: pnl-social-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-traders-api-openapi.yml
auth_types: []
description: Authentication schemes for PNL API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PNL Authentication
name_suffix: Authentication
oauth_flows: []
overview: PNL declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PNL
provider_slug: pnl-social
scheme_count: 1
schemes:
- evidence: 'A PNL key Authorization: Bearer $PNL_KEY'
  header: Authorization
  how_to_obtain: Get a key
  location: header
  name: Authorization
  type: http-bearer
slug: pnl-social-authentication
source_filename: pnl-social-authentication.yml
source_heading: Authentication Profile
source_url: https://pnl.social/learn/api-key-vs-wallet-signing
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pnl.social/learn/api-key-vs-wallet-signing\nsources:\n- https://pnl.social/learn/api-key-vs-wallet-signing\n- https://pnl.social/docs/reference/market\n- https://pnl.social/tools/get-token\n- https://pnl.social/tools/get-token-history\ndescription: Authentication schemes for PNL API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'A PNL key Authorization: Bearer $PNL_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Get a key\ndocs: https://pnl.social/learn/api-key-vs-wallet-signing\n"
source_yaml_url: https://artifacts.apis.io/pnl-social/authentication/pnl-social-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Trading
- Onchain
- Data
---
