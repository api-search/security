---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fluid-io-blocknumber-api-openapi.yml
  format: yaml
  label: Fluid BLOCKNUMBER API
  slug: fluid-io-blocknumber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-blocknumber-api-openapi.yml
- filename: fluid-io-borrowing-api-openapi.yml
  format: yaml
  label: Fluid BORROWING API
  slug: fluid-io-borrowing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-borrowing-api-openapi.yml
- filename: fluid-io-chainid-api-openapi.yml
  format: yaml
  label: Fluid CHAINID API
  slug: fluid-io-chainid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-chainid-api-openapi.yml
- filename: fluid-io-dex-transactions-api-openapi.yml
  format: yaml
  label: Fluid DEX TRANSACTIONS API
  slug: fluid-io-dex-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-dex-transactions-api-openapi.yml
- filename: fluid-io-dexes-api-openapi.yml
  format: yaml
  label: Fluid DEXES API
  slug: fluid-io-dexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-dexes-api-openapi.yml
- filename: fluid-io-etherfi-api-openapi.yml
  format: yaml
  label: Fluid ETHERFI API
  slug: fluid-io-etherfi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-etherfi-api-openapi.yml
- filename: fluid-io-fluid-api-api-openapi.yml
  format: yaml
  label: Fluid Fluid API
  slug: fluid-io-fluid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-fluid-api-api-openapi.yml
- filename: fluid-io-fluid-tokens-api-openapi.yml
  format: yaml
  label: Fluid FLUID TOKENS API
  slug: fluid-io-fluid-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-fluid-tokens-api-openapi.yml
- filename: fluid-io-ip-api-openapi.yml
  format: yaml
  label: Fluid Ip API
  slug: fluid-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-ip-api-openapi.yml
- filename: fluid-io-kelp-api-openapi.yml
  format: yaml
  label: Fluid KELP API
  slug: fluid-io-kelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-kelp-api-openapi.yml
- filename: fluid-io-lending-api-openapi.yml
  format: yaml
  label: Fluid LENDING API
  slug: fluid-io-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-lending-api-openapi.yml
- filename: fluid-io-liquidity-api-openapi.yml
  format: yaml
  label: Fluid LIQUIDITY API
  slug: fluid-io-liquidity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-liquidity-api-openapi.yml
- filename: fluid-io-liquidity-tokens-api-openapi.yml
  format: yaml
  label: Fluid LIQUIDITY TOKENS API
  slug: fluid-io-liquidity-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-liquidity-tokens-api-openapi.yml
- filename: fluid-io-nfts-api-openapi.yml
  format: yaml
  label: Fluid NFTS API
  slug: fluid-io-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-nfts-api-openapi.yml
- filename: fluid-io-rewards-api-openapi.yml
  format: yaml
  label: Fluid REWARDS API
  slug: fluid-io-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-rewards-api-openapi.yml
- filename: fluid-io-smart-lending-api-openapi.yml
  format: yaml
  label: Fluid SMART LENDING API
  slug: fluid-io-smart-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-smart-lending-api-openapi.yml
- filename: fluid-io-staking-apr-api-openapi.yml
  format: yaml
  label: Fluid STAKING APR API
  slug: fluid-io-staking-apr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-staking-apr-api-openapi.yml
- filename: fluid-io-stats-api-openapi.yml
  format: yaml
  label: Fluid STATS API
  slug: fluid-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-stats-api-openapi.yml
- filename: fluid-io-tokens-api-openapi.yml
  format: yaml
  label: Fluid TOKENS API
  slug: fluid-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-tokens-api-openapi.yml
- filename: fluid-io-users-api-openapi.yml
  format: yaml
  label: Fluid USERS API
  slug: fluid-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-users-api-openapi.yml
- filename: fluid-io-vaults-api-openapi.yml
  format: yaml
  label: Fluid VAULTS API
  slug: fluid-io-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-vaults-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fluid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fluid secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fluid
provider_slug: fluid-io
scheme_count: 1
schemes:
- applied_to_operations: 0
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/fluid-io-openapi.yml
  type: http
slug: fluid-io-authentication
source_filename: fluid-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource:\n- openapi/fluid-io-openapi.yml\n- https://docs.fluid.io/fluid-integration/lending/read/positions.html\ndocs: https://docs.fluid.io/fluid-integration/\nsummary:\n  types:\n  - http\n  required: false\n  note: 'All 90 operations in the provider-served OpenAPI declare `security: []`; the BearerAuth scheme is declared in components but applied to no operation. The docs examples call the API with no credentials (e.g. curl -X GET \"https://api.fluid.instadapp.io/v2/lending/1/users/0x.../positions\") and the docs describe no API key, signup or OAuth flow.'\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  applied_to_operations: 0\n  sources:\n  - openapi/fluid-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fluid-io/authentication/fluid-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- DeFi
- Lending
- Decentralized Exchange
- Blockchain
- Ethereum
- Smart Contracts
- Cryptocurrency
---
