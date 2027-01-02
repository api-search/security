---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tronergy-io-api-keys-api-openapi.yml
  format: yaml
  label: Tronergy API keys API
  slug: tronergy-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-api-keys-api-openapi.yml
- filename: tronergy-io-balance-api-openapi.yml
  format: yaml
  label: Tronergy Balance API
  slug: tronergy-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-balance-api-openapi.yml
- filename: tronergy-io-batches-api-openapi.yml
  format: yaml
  label: Tronergy Batches API
  slug: tronergy-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-batches-api-openapi.yml
- filename: tronergy-io-checkout-api-openapi.yml
  format: yaml
  label: Tronergy Checkout API
  slug: tronergy-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-checkout-api-openapi.yml
- filename: tronergy-io-operations-api-openapi.yml
  format: yaml
  label: Tronergy Operations API
  slug: tronergy-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-operations-api-openapi.yml
- filename: tronergy-io-pricing-api-openapi.yml
  format: yaml
  label: Tronergy Pricing API
  slug: tronergy-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-pricing-api-openapi.yml
- filename: tronergy-io-relays-api-openapi.yml
  format: yaml
  label: Tronergy Relays API
  slug: tronergy-io-relays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-relays-api-openapi.yml
- filename: tronergy-io-webhooks-api-openapi.yml
  format: yaml
  label: Tronergy Webhooks API
  slug: tronergy-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for Tronergy API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tronergy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tronergy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tronergy
provider_slug: tronergy-io
scheme_count: 1
schemes:
- evidence: Create a Tronergy API key, send it in the x-api-key header and keep it safe on your server.
  header: x-api-key
  how_to_obtain: Create a key via the dashboard (Create a free account or log in, open API keys and click Create key).
  location: header
  name: ApiKey
  type: apiKey
slug: tronergy-io-authentication
source_filename: tronergy-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tronergy.io/docs/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.tronergy.io/docs/authentication\nsources:\n- https://docs.tronergy.io/docs/authentication\n- https://docs.tronergy.io/docs/guides/energy-without-account\n- https://docs.tronergy.io/docs/api/api-keys\n- https://docs.tronergy.io/docs/api/pricing\ndescription: Authentication methods for Tronergy API\nschemes:\n- type: apiKey\n  name: ApiKey\n  evidence: Create a Tronergy API key, send it in the x-api-key header and keep it safe on your server.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key via the dashboard (Create a free account or log in, open API keys and click Create key).\nnote: No OAuth2, HTTP bearer, or other authentication schemes are documented.\ndocs: https://docs.tronergy.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/tronergy-io/authentication/tronergy-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- TRON
- Blockchain
- Cryptocurrency
- USDT
- Energy Rental
- Payments
- Gasless Transactions
- Web3
---
