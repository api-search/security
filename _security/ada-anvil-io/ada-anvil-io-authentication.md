---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ada-anvil-io-analytics-api-openapi.yml
  format: yaml
  label: Anvil Analytics API
  slug: ada-anvil-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-analytics-api-openapi.yml
- filename: ada-anvil-io-blueprints-api-openapi.yml
  format: yaml
  label: Anvil Blueprints API
  slug: ada-anvil-io-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-blueprints-api-openapi.yml
- filename: ada-anvil-io-marketplace-api-openapi.yml
  format: yaml
  label: Anvil Marketplace API
  slug: ada-anvil-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-marketplace-api-openapi.yml
- filename: ada-anvil-io-otc-api-openapi.yml
  format: yaml
  label: Anvil OTC API
  slug: ada-anvil-io-otc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-otc-api-openapi.yml
- filename: ada-anvil-io-schemas-api-openapi.yml
  format: yaml
  label: Anvil Schemas API
  slug: ada-anvil-io-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-schemas-api-openapi.yml
- filename: ada-anvil-io-tournaments-api-openapi.yml
  format: yaml
  label: Anvil Tournaments API
  slug: ada-anvil-io-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-tournaments-api-openapi.yml
- filename: ada-anvil-io-transactions-api-openapi.yml
  format: yaml
  label: Anvil Transactions API
  slug: ada-anvil-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-transactions-api-openapi.yml
- filename: ada-anvil-io-utils-api-openapi.yml
  format: yaml
  label: Anvil Utils API
  slug: ada-anvil-io-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-utils-api-openapi.yml
- filename: ada-anvil-io-validators-api-openapi.yml
  format: yaml
  label: Anvil Validators API
  slug: ada-anvil-io-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-validators-api-openapi.yml
- filename: ada-anvil-io-vestings-api-openapi.yml
  format: yaml
  label: Anvil Vestings API
  slug: ada-anvil-io-vestings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-vestings-api-openapi.yml
- filename: ada-anvil-io-wallets-api-openapi.yml
  format: yaml
  label: Anvil Wallets API
  slug: ada-anvil-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-wallets-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Anvil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anvil secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Anvil
provider_slug: ada-anvil-io
scheme_count: 1
schemes:
- description: 'Send the API key in the X-Api-Key header on every request. Two keys are issued: a Testnet Key for Preprod and Preview, and a Mainnet Key used exclusively on Mainnet. Each key enforces daily usage limits and burst configurations.'
  environment_scoped: true
  in: header
  key_issuance: Self-serve portal at https://ada-anvil.io/api-keys; fallback email hello@ada-anvil.io.
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/ada-anvil-io-openapi.yml
  type: apiKey
slug: ada-anvil-io-authentication
source_filename: ada-anvil-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://dev.ada-anvil.io/anvil-api/authentication.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/ada-anvil-io-openapi.yml\n  description: 'Send the API key in the X-Api-Key header on every request. Two keys are issued: a Testnet Key for Preprod and Preview, and a Mainnet Key used exclusively on Mainnet. Each key enforces daily usage limits and burst configurations.'\n  key_issuance: Self-serve portal at https://ada-anvil.io/api-keys; fallback email hello@ada-anvil.io.\n  environment_scoped: true\ndocs: https://dev.ada-anvil.io/anvil-api/authentication\nderived_from: openapi/ada-anvil-io-openapi.yml\nother:\n- name: CIP-8 message signing\n  note: CIP-8 wallet signatures are used to prove wallet ownership for application auth flows and some marketplace operations (e.g. trade decline requires a CIP-30 data signature).\n\
  \  docs: https://dev.ada-anvil.io/developer-tools/cip8-auth-guide\n"
source_yaml_url: https://artifacts.apis.io/ada-anvil-io/authentication/ada-anvil-io-authentication.yml
summary_line: apiKey · header apiKey · 1 scheme
tags:
- Company
- Blockchain
- Cardano
- Web3
- NFT
- Smart Contracts
- Transactions
- Wallets
---
