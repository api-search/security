---
anonymous_access: true
api_key_in: []
api_specs:
- filename: jetforge-io-health-api-openapi.yml
  format: yaml
  label: JetForge Health API
  slug: jetforge-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-health-api-openapi.yml
- filename: jetforge-io-markets-api-openapi.yml
  format: yaml
  label: JetForge Markets API
  slug: jetforge-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-markets-api-openapi.yml
- filename: jetforge-io-quote-api-openapi.yml
  format: yaml
  label: JetForge Quote API
  slug: jetforge-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-quote-api-openapi.yml
- filename: jetforge-io-trade-api-openapi.yml
  format: yaml
  label: JetForge Trade API
  slug: jetforge-io-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-trade-api-openapi.yml
- filename: jetforge-io-wallet-api-openapi.yml
  format: yaml
  label: JetForge Wallet API
  slug: jetforge-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-wallet-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: JetForge Authentication
name_suffix: Authentication
oauth_flows: []
overview: JetForge declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: JetForge
provider_slug: jetforge-io
scheme_count: 1
schemes:
- applies_to:
  - https://jetforge.io/api/v1
  - https://jetforge.io/api/mcp
  - https://api.jetforge.io/api/coingecko
  description: No API key or authentication required, and it can be called from any website.
  name: none
  type: none
slug: jetforge-io-authentication
source_filename: jetforge-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://jetforge.io/docs/api\ndocs: https://jetforge.io/docs/api\nschemes:\n- name: none\n  type: none\n  description: No API key or authentication required, and it can be called from any website.\n  applies_to:\n  - https://jetforge.io/api/v1\n  - https://jetforge.io/api/mcp\n  - https://api.jetforge.io/api/coingecko\nnote: The OpenAPI declares no securitySchemes, matching the docs. Transactions are authorized client-side by the caller signing with its own Solana wallet; JetForge never receives private keys.\n"
source_yaml_url: https://artifacts.apis.io/jetforge-io/authentication/jetforge-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Solana
- Blockchain
- Cryptocurrency
- Token Launchpad
- Decentralized Finance
- Market Data
- Trading
- MCP
---
