---
anonymous_access: false
api_key_in: []
api_specs:
- filename: toll402-dev-api-openapi.json
  format: json
  label: Toll402 Api API
  slug: toll402-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toll402-dev/openapi/_original/toll402-dev-api-openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Toll402 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Toll402 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Toll402
provider_slug: toll402-dev
scheme_count: 1
schemes:
- evidence: 'Wrap your HTTP client with an x402 payer (below) — or send the header x-toll402-key: tk_…'
  header: x-toll402-key
  how_to_obtain: Obtain an API key by purchasing prepaid credits at https://toll402.dev/credits or by having a wallet with USDC on Base (x402).
  location: header
  name: x-toll402-key
  type: apiKey
slug: toll402-dev-authentication
source_filename: toll402-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://toll402.dev/v1/quickstart
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://toll402.dev/v1/quickstart\nsources:\n- https://toll402.dev/v1/quickstart\nschemes:\n- type: apiKey\n  name: x-toll402-key\n  evidence: 'Wrap your HTTP client with an x402 payer (below) — or send the header x-toll402-key: tk_…'\n  location: header\n  header: x-toll402-key\n  how_to_obtain: Obtain an API key by purchasing prepaid credits at https://toll402.dev/credits or by having a wallet with USDC on Base (x402).\ndocs: https://toll402.dev/v1/quickstart\n"
source_yaml_url: https://artifacts.apis.io/toll402-dev/authentication/toll402-dev-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Payments
- Tools
- Directory
- Marketplace
---
