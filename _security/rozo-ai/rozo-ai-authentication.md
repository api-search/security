---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rozo-ai-discovery-api-openapi.yml
  format: yaml
  label: ROZO Discovery API
  slug: rozo-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-discovery-api-openapi.yml
- filename: rozo-ai-orders-api-openapi.yml
  format: yaml
  label: ROZO Orders API
  slug: rozo-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-orders-api-openapi.yml
- filename: rozo-ai-ownership-api-openapi.yml
  format: yaml
  label: ROZO Ownership API
  slug: rozo-ai-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-ownership-api-openapi.yml
- filename: rozo-ai-payments-api-openapi.yml
  format: yaml
  label: ROZO Payments API
  slug: rozo-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-payments-api-openapi.yml
- filename: rozo-ai-quotes-api-openapi.yml
  format: yaml
  label: ROZO Quotes API
  slug: rozo-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-quotes-api-openapi.yml
- filename: rozo-ai-stellar-signing-api-openapi.yml
  format: yaml
  label: ROZO Stellar signing API
  slug: rozo-ai-stellar-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-stellar-signing-api-openapi.yml
auth_types: []
description: Authentication for Rozo Merchant API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ROZO Authentication
name_suffix: Authentication
oauth_flows: []
overview: ROZO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ROZO
provider_slug: rozo-ai
scheme_count: 1
schemes:
- evidence: The server sends the key in `X-API-Key`.
  header: X-API-Key
  how_to_obtain: Create an Orders or Admin key in the Rozo partner portal (Settings → API Keys) and set it in the environment variable ROZO_API_KEY.
  location: header
  name: API Key
  type: apiKey
slug: rozo-ai-authentication
source_filename: rozo-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rozo.ai/integration/api-doc/merchant-api/merchant-api-keys.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rozo.ai/integration/api-doc/merchant-api/merchant-api-keys.md\nsources:\n- https://docs.rozo.ai/integration/api-doc/merchant-api/merchant-api-keys.md\n- https://docs.rozo.ai/start/supported-tokens-and-chains.md\n- https://docs.rozo.ai/start/supported-tokens-and-chains/usdt-tron-to-usdc-stellar.md\n- https://docs.rozo.ai/start/supported-tokens-and-chains/usdt-tron-to-usdc-base.md\ndescription: Authentication for Rozo Merchant API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The server sends the key in `X-API-Key`.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an Orders or Admin key in the Rozo partner portal (Settings → API Keys) and set it in the environment variable ROZO_API_KEY.\nnote: No other authentication schemes (OAuth2, http-bearer, etc.) are documented on the provided pages.\ndocs: https://docs.rozo.ai/integration/api-doc/merchant-api/merchant-api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/rozo-ai/authentication/rozo-ai-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Crypto Payments
- AI Marketplace
- Stablecoins
- Payments Platform
---
