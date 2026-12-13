---
anonymous_access: false
api_key_in: []
api_specs:
- filename: figmentnetworks-addresses-api-openapi.yml
  format: yaml
  label: Figment Addresses API
  slug: figmentnetworks-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-addresses-api-openapi.yml
- filename: figmentnetworks-avalanche-api-openapi.yml
  format: yaml
  label: Figment Avalanche API
  slug: figmentnetworks-avalanche-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-avalanche-api-openapi.yml
- filename: figmentnetworks-blockfrost-projects-api-openapi.yml
  format: yaml
  label: Figment Blockfrost Projects API
  slug: figmentnetworks-blockfrost-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-blockfrost-projects-api-openapi.yml
- filename: figmentnetworks-cardano-api-openapi.yml
  format: yaml
  label: Figment Cardano API
  slug: figmentnetworks-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-cardano-api-openapi.yml
- filename: figmentnetworks-cosmos-api-openapi.yml
  format: yaml
  label: Figment Cosmos API
  slug: figmentnetworks-cosmos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-cosmos-api-openapi.yml
- filename: figmentnetworks-ethereum-api-openapi.yml
  format: yaml
  label: Figment Ethereum API
  slug: figmentnetworks-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-ethereum-api-openapi.yml
- filename: figmentnetworks-near-api-openapi.yml
  format: yaml
  label: Figment NEAR API
  slug: figmentnetworks-near-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-near-api-openapi.yml
- filename: figmentnetworks-polkadot-api-openapi.yml
  format: yaml
  label: Figment Polkadot API
  slug: figmentnetworks-polkadot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-polkadot-api-openapi.yml
- filename: figmentnetworks-polygon-api-openapi.yml
  format: yaml
  label: Figment Polygon API
  slug: figmentnetworks-polygon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-polygon-api-openapi.yml
- filename: figmentnetworks-rewards-api-openapi.yml
  format: yaml
  label: Figment Rewards API
  slug: figmentnetworks-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-rewards-api-openapi.yml
- filename: figmentnetworks-solana-api-openapi.yml
  format: yaml
  label: Figment Solana API
  slug: figmentnetworks-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-solana-api-openapi.yml
- filename: figmentnetworks-stablecoins-api-openapi.yml
  format: yaml
  label: Figment Stablecoins API
  slug: figmentnetworks-stablecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-stablecoins-api-openapi.yml
- filename: figmentnetworks-statements-api-openapi.yml
  format: yaml
  label: Figment Statements API
  slug: figmentnetworks-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-statements-api-openapi.yml
- filename: figmentnetworks-sui-api-openapi.yml
  format: yaml
  label: Figment Sui API
  slug: figmentnetworks-sui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-sui-api-openapi.yml
- filename: figmentnetworks-validators-api-openapi.yml
  format: yaml
  label: Figment Validators API
  slug: figmentnetworks-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-validators-api-openapi.yml
auth_types: []
description: Authentication schemes for Figment API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Figment Authentication
name_suffix: Authentication
oauth_flows: []
overview: Figment declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Figment
provider_slug: figmentnetworks
scheme_count: 1
schemes:
- evidence: The Figment API uses API keys to authenticate requests. It expects the API key to be passed in `x-api-key` header.
  header: x-api-key
  how_to_obtain: You can view and manage your API keys in the Figment app's Developers section.
  location: header
  name: API Key
  type: apiKey
slug: figmentnetworks-authentication
source_filename: figmentnetworks-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.figment.io/reference/authentication.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.figment.io/reference/authentication.md\nsources:\n- https://docs.figment.io/reference/authentication.md\n- https://docs.figment.io/reference/authentication\n- https://docs.figment.io/docs/signing-transactions.md\n- https://docs.figment.io/docs/signing-transactions-with-the-fireblocks-api.md\ndescription: Authentication schemes for Figment API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The Figment API uses API keys to authenticate requests. It expects the API key to be passed in `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: You can view and manage your API keys in the Figment app's Developers section.\ndocs: https://docs.figment.io/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/figmentnetworks/authentication/figmentnetworks-authentication.yml
summary_line: 1 scheme
tags:
- Staking
- Developers
- Ethereum
- Solana
- Polkadot
---
