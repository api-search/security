---
anonymous_access: false
api_key_in: []
api_specs:
- filename: morpho-actions-api-openapi.yml
  format: yaml
  label: Morpho Actions API
  slug: morpho-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-actions-api-openapi.yml
- filename: morpho-blocks-api-openapi.yml
  format: yaml
  label: Morpho Blocks API
  slug: morpho-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-blocks-api-openapi.yml
- filename: morpho-blue-api-openapi.yml
  format: yaml
  label: Morpho Blue API
  slug: morpho-blue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-blue-api-openapi.yml
- filename: morpho-books-api-openapi.yml
  format: yaml
  label: Morpho Books API
  slug: morpho-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-books-api-openapi.yml
- filename: morpho-chains-api-openapi.yml
  format: yaml
  label: Morpho Chains API
  slug: morpho-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-chains-api-openapi.yml
- filename: morpho-curators-api-openapi.yml
  format: yaml
  label: Morpho Curators API
  slug: morpho-curators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-curators-api-openapi.yml
- filename: morpho-markets-api-openapi.yml
  format: yaml
  label: Morpho Markets API
  slug: morpho-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-markets-api-openapi.yml
- filename: morpho-mempool-api-openapi.yml
  format: yaml
  label: Morpho Mempool API
  slug: morpho-mempool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-mempool-api-openapi.yml
- filename: morpho-midnight-api-openapi.yml
  format: yaml
  label: Morpho Midnight API
  slug: morpho-midnight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-midnight-api-openapi.yml
- filename: morpho-offer-groups-api-openapi.yml
  format: yaml
  label: Morpho Offer Groups API
  slug: morpho-offer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-offer-groups-api-openapi.yml
- filename: morpho-oracles-api-openapi.yml
  format: yaml
  label: Morpho Oracles API
  slug: morpho-oracles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-oracles-api-openapi.yml
- filename: morpho-positions-api-openapi.yml
  format: yaml
  label: Morpho Positions API
  slug: morpho-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-positions-api-openapi.yml
- filename: morpho-token-api-openapi.yml
  format: yaml
  label: Morpho Token API
  slug: morpho-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-token-api-openapi.yml
- filename: morpho-tokens-api-openapi.yml
  format: yaml
  label: Morpho Tokens API
  slug: morpho-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-tokens-api-openapi.yml
- filename: morpho-transactions-api-openapi.yml
  format: yaml
  label: Morpho Transactions API
  slug: morpho-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-transactions-api-openapi.yml
- filename: morpho-vaults-v1-api-openapi.yml
  format: yaml
  label: Morpho Vaults V1 API
  slug: morpho-vaults-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-vaults-v1-api-openapi.yml
- filename: morpho-vaults-v2-api-openapi.yml
  format: yaml
  label: Morpho Vaults V2 API
  slug: morpho-vaults-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-vaults-v2-api-openapi.yml
auth_types: []
description: Authentication methods for Morpho APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Morpho Authentication
name_suffix: Authentication
oauth_flows: []
overview: Morpho declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Morpho
provider_slug: morpho
scheme_count: 1
schemes:
- evidence: The private API at `https://private.api.morpho.org` authenticates requests with your API key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Request an API key via the form on https://docs.morpho.org/request-api-key/
  location: header
  name: API Key
  type: apiKey
slug: morpho-authentication
source_filename: morpho-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.morpho.org/request-api-key/
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.morpho.org/request-api-key/\nsources:\n- https://docs.morpho.org/request-api-key/\n- https://docs.morpho.org/learn/governance/morpho-token.md\n- https://docs.morpho.org/curate/concepts/permissioned-assets.md\n- https://docs.morpho.org/api/global/get-token.md\ndescription: Authentication methods for Morpho APIs\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The private API at `https://private.api.morpho.org` authenticates requests with your API key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Request an API key via the form on https://docs.morpho.org/request-api-key/\nnote: No OAuth2, HTTP, JWT, HMAC, MTLS, or other authentication schemes are documented on the provided pages.\ndocs: https://docs.morpho.org/request-api-key/\n"
source_yaml_url: https://artifacts.apis.io/morpho/authentication/morpho-authentication.yml
summary_line: 1 scheme
tags:
- DeFi
- Lending
- Borrowing
- Collateral
- Liquidations
- Rewards
- Markets
- Vault
- Web3
---
