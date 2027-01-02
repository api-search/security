---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pokeinvest-io-cards-api-openapi.yml
  format: yaml
  label: PokeInvest Cards API
  slug: pokeinvest-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-cards-api-openapi.yml
- filename: pokeinvest-io-files-api-openapi.yml
  format: yaml
  label: PokeInvest Files API
  slug: pokeinvest-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-files-api-openapi.yml
- filename: pokeinvest-io-keys-api-openapi.yml
  format: yaml
  label: PokeInvest Keys API
  slug: pokeinvest-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-keys-api-openapi.yml
- filename: pokeinvest-io-scanner-api-openapi.yml
  format: yaml
  label: PokeInvest Scanner API
  slug: pokeinvest-io-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-scanner-api-openapi.yml
- filename: pokeinvest-io-search-api-openapi.yml
  format: yaml
  label: PokeInvest Search API
  slug: pokeinvest-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-search-api-openapi.yml
- filename: pokeinvest-io-sets-api-openapi.yml
  format: yaml
  label: PokeInvest Sets API
  slug: pokeinvest-io-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-sets-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PokeInvest Authentication
name_suffix: Authentication
oauth_flows: []
overview: PokeInvest secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PokeInvest
provider_slug: pokeinvest-io
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/pokeinvest-io-openapi.yml
  type: apiKey
- name: BearerKey
  scheme: bearer
  sources:
  - openapi/pokeinvest-io-openapi.yml
  type: http
slug: pokeinvest-io-authentication
source_filename: pokeinvest-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.pokeinvest.io/developers ; openapi/pokeinvest-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/pokeinvest-io-openapi.yml\n- name: BearerKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/pokeinvest-io-openapi.yml\ndocs: https://www.pokeinvest.io/developers\nanonymous_access: 'No key and no sign-up: card endpoints answer 50 calls a day per address without a key; search needs no key at all.'\nkey_issuance: POST /data-api/free with an email issues a free key instantly (1,000 calls a month); paid keys arrive by email after Stripe checkout.\nnotes:\n- Send the key as the X-API-Key header.\n- The MCP server takes a free or paid key as a Bearer token.\n- A call made from a web page on another site (a browser fetch) always needs a key.\n"
source_yaml_url: https://artifacts.apis.io/pokeinvest-io/authentication/pokeinvest-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Pokemon
- Trading Cards
- Collectibles
- Pricing Data
- Card Grading
- Market Data
- MCP
---
