---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vike-io-openapi-generated.yml
  format: yaml
  label: Vike API
  slug: vike-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vike-io/openapi/_ae-authored/vike-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Vike Data API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vike Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vike declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vike
provider_slug: vike-io
scheme_count: 2
schemes:
- evidence: 'Send the header X-API-KEY: vk_… on every request.'
  header: X-API-KEY
  how_to_obtain: Create a key on /account?tab=api-keys after signing in; the key starts with vk_.
  location: header
  name: X-API-KEY
  type: apiKey
- evidence: 'OAuth clients: Authorization: Bearer vk_oat_… .'
  header: Authorization
  how_to_obtain: Obtain an OAuth 2.1 access token (vk_oat_…) via the Vike OAuth sign‑in flow.
  location: header
  name: Authorization
  type: http-bearer
slug: vike-io-authentication
source_filename: vike-io-authentication.yml
source_heading: Authentication Profile
source_url: https://vike.io/data/api
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vike.io/data/api\nsources:\n- https://vike.io/data/api\n- https://vike.io/data/onchain/tokens\n- https://vike.io/hyperliquid/token/xyz:CL\n- https://vike.io/hyperliquid/token/xyz:MU\ndescription: Authentication methods for Vike Data API\nschemes:\n- type: apiKey\n  name: X-API-KEY\n  evidence: 'Send the header X-API-KEY: vk_… on every request.'\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Create a key on /account?tab=api-keys after signing in; the key starts with vk_.\n- type: http-bearer\n  name: Authorization\n  evidence: 'OAuth clients: Authorization: Bearer vk_oat_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an OAuth 2.1 access token (vk_oat_…) via the Vike OAuth sign‑in flow.\ndocs: https://vike.io/data/api\n"
source_yaml_url: https://artifacts.apis.io/vike-io/authentication/vike-io-authentication.yml
summary_line: 2 schemes
tags:
- Crypto Data API
- Market Data
- On-Chain Analytics
- Prediction Markets
- Trading Analytics
---
