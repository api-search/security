---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kryptr-io-dashboard-api-openapi.yml
  format: yaml
  label: kryptr.io Dashboard API
  slug: kryptr-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-dashboard-api-openapi.yml
- filename: kryptr-io-dashboard-wallets-api-openapi.yml
  format: yaml
  label: kryptr.io Dashboard wallets API
  slug: kryptr-io-dashboard-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-dashboard-wallets-api-openapi.yml
- filename: kryptr-io-public-api-openapi.yml
  format: yaml
  label: kryptr.io Public API
  slug: kryptr-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-public-api-openapi.yml
- filename: kryptr-io-swaps-api-openapi.yml
  format: yaml
  label: kryptr.io Swaps API
  slug: kryptr-io-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-swaps-api-openapi.yml
- filename: kryptr-io-transfers-api-openapi.yml
  format: yaml
  label: kryptr.io Transfers API
  slug: kryptr-io-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-transfers-api-openapi.yml
- filename: kryptr-io-wallets-api-openapi.yml
  format: yaml
  label: kryptr.io Wallets API
  slug: kryptr-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-wallets-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: kryptr.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: kryptr.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: kryptr.io
provider_slug: kryptr-io
scheme_count: 1
schemes:
- evidence: 'curl -X POST https://api.kryptr.io/api/v1/wallets/$WALLET/transfers/fee-quote \ -H "X-API-Key: pk_live_..." -H "X-Timestamp: $TS" -H "X-Signature: $SIG"'
  header: X-API-Key
  location: header
  name: API Key
  type: apiKey
slug: kryptr-io-authentication
source_filename: kryptr-io-authentication.yml
source_heading: Authentication Profile
source_url: https://kryptr.io/blog/send-usdt-without-trx-or-eth/
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kryptr.io/blog/send-usdt-without-trx-or-eth/\nsources:\n- https://kryptr.io/blog/send-usdt-without-trx-or-eth/\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'curl -X POST https://api.kryptr.io/api/v1/wallets/$WALLET/transfers/fee-quote \\ -H \"X-API-Key: pk_live_...\" -H \"X-Timestamp: $TS\"\n    -H \"X-Signature: $SIG\"'\n  location: header\n  header: X-API-Key\ndocs: https://kryptr.io/blog/send-usdt-without-trx-or-eth/\n"
source_yaml_url: https://artifacts.apis.io/kryptr-io/authentication/kryptr-io-authentication.yml
summary_line: 1 scheme
tags:
- Cryptocurrency
- Wallets
- Payments
- Crypto Wallet
- API
- Multi‑Chain
- Developer Tools
---
