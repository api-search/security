---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Exponent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Exponent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Exponent
provider_slug: exponent
scheme_count: 1
schemes:
- description: No authentication scheme is documented for the HTTP API at https://api.exponent.finance. The 67 API reference pages under /api-documentation/ give curl, Python and JavaScript examples that send no API key, bearer token or Authorization header (only "Content-Type application/json" on the two POST lookup endpoints, /py-prices and /token-metadata). No OpenAPI securitySchemes exist because no OpenAPI is published.
  type: none
slug: exponent-authentication
source_filename: exponent-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.exponent.finance/api-documentation/introduction.md\ndocs: https://docs.exponent.finance/api-documentation/introduction\nschemes:\n- type: none\n  description: No authentication scheme is documented for the HTTP API at https://api.exponent.finance. The 67 API reference pages under /api-documentation/ give curl, Python and JavaScript examples that send no API key, bearer token or Authorization header (only \"Content-Type application/json\" on the two POST lookup endpoints, /py-prices and /token-metadata). No OpenAPI securitySchemes exist because no OpenAPI is published.\nnote: Onchain actions are authorised by Solana wallet signatures through the TypeScript SDK, not by API credentials; that is a transaction-signing model, not an API authentication scheme. Not probed live.\n"
source_yaml_url: https://artifacts.apis.io/exponent/authentication/exponent-authentication.yml
summary_line: 1 scheme
tags:
- Company
- DeFi
- Solana
- Yield Trading
- Interest Rates
- Blockchain
- Cryptocurrency
- Market Data
---
