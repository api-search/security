---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pokewallet-io-games-api-openapi.yml
  format: yaml
  label: PokéWallet Games API
  slug: pokewallet-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-games-api-openapi.yml
- filename: pokewallet-io-meta-api-openapi.yml
  format: yaml
  label: PokéWallet Meta API
  slug: pokewallet-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-meta-api-openapi.yml
- filename: pokewallet-io-onepiece-api-openapi.yml
  format: yaml
  label: PokéWallet Onepiece API
  slug: pokewallet-io-onepiece-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-onepiece-api-openapi.yml
- filename: pokewallet-io-pokemon-api-openapi.yml
  format: yaml
  label: PokéWallet Pokemon API
  slug: pokewallet-io-pokemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-pokemon-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: PokéWallet Authentication
name_suffix: Authentication
oauth_flows: []
overview: PokéWallet secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PokéWallet
provider_slug: pokewallet-io
scheme_count: 2
schemes:
- description: Key with the `pk_` prefix. Never in the query string (it gives 401).
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/pokewallet-io-openapi.yml
  type: apiKey
- description: The same `pk_…` key as an `Authorization` Bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/pokewallet-io-openapi.yml
  type: http
slug: pokewallet-io-authentication
source_filename: pokewallet-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/pokewallet-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Key with the `pk_` prefix. Never in the query string (it gives 401).\n  sources:\n  - openapi/pokewallet-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: The same `pk_…` key as an `Authorization` Bearer token.\n  sources:\n  - openapi/pokewallet-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pokewallet-io/authentication/pokewallet-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Trading Cards
- Pokemon
- Pricing Data
- Collectibles
- Games
- MCP
- Market Data
---
