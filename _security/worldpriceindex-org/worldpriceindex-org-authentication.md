---
anonymous_access: false
api_key_in: []
api_specs:
- filename: worldpriceindex-org-adobe-api-openapi.yml
  format: yaml
  label: World Price Index Adobe API
  slug: worldpriceindex-org-adobe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-adobe-api-openapi.yml
- filename: worldpriceindex-org-apple-products-api-openapi.yml
  format: yaml
  label: World Price Index Apple products API
  slug: worldpriceindex-org-apple-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-apple-products-api-openapi.yml
- filename: worldpriceindex-org-commodities-api-openapi.yml
  format: yaml
  label: World Price Index Commodities API
  slug: worldpriceindex-org-commodities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-commodities-api-openapi.yml
- filename: worldpriceindex-org-commodity-series-api-openapi.yml
  format: yaml
  label: World Price Index Commodity series API
  slug: worldpriceindex-org-commodity-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-commodity-series-api-openapi.yml
- filename: worldpriceindex-org-countries-api-openapi.yml
  format: yaml
  label: World Price Index Countries API
  slug: worldpriceindex-org-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-countries-api-openapi.yml
- filename: worldpriceindex-org-fx-api-openapi.yml
  format: yaml
  label: World Price Index FX API
  slug: worldpriceindex-org-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-fx-api-openapi.yml
- filename: worldpriceindex-org-icloud-api-openapi.yml
  format: yaml
  label: World Price Index I Cloud+ API
  slug: worldpriceindex-org-icloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-icloud-api-openapi.yml
- filename: worldpriceindex-org-indicators-api-openapi.yml
  format: yaml
  label: World Price Index Indicators API
  slug: worldpriceindex-org-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-indicators-api-openapi.yml
- filename: worldpriceindex-org-netflix-api-openapi.yml
  format: yaml
  label: World Price Index Netflix API
  slug: worldpriceindex-org-netflix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-netflix-api-openapi.yml
- filename: worldpriceindex-org-revolut-api-openapi.yml
  format: yaml
  label: World Price Index Revolut API
  slug: worldpriceindex-org-revolut-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-revolut-api-openapi.yml
- filename: worldpriceindex-org-series-api-openapi.yml
  format: yaml
  label: World Price Index Series API
  slug: worldpriceindex-org-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-series-api-openapi.yml
- filename: worldpriceindex-org-spotify-api-openapi.yml
  format: yaml
  label: World Price Index Spotify API
  slug: worldpriceindex-org-spotify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-spotify-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: World Price Index Authentication
name_suffix: Authentication
oauth_flows: []
overview: World Price Index secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: World Price Index
provider_slug: worldpriceindex-org
scheme_count: 1
schemes:
- bearerFormat: WPI API key
  description: 'Send the API key as a bearer token on every request. Keys start with the prefix

    "wpi_live_". Create and revoke keys from the dashboard at

    https://worldpriceindex.org/dashboard/keys.

    '
  header: 'Authorization: Bearer <key>'
  key_management_url: https://worldpriceindex.org/dashboard/keys
  key_prefixes:
  - wpi_live_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/worldpriceindex-org-openapi.yml
  - https://worldpriceindex.org/docs/api
  type: http
slug: worldpriceindex-org-authentication
source_filename: worldpriceindex-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n  - https://api.worldpriceindex.org/api/openapi.json\n  - https://worldpriceindex.org/docs/api\ndocs: https://worldpriceindex.org/docs/api\nsummary:\n  types:\n    - http\nschemes:\n  - name: bearerAuth\n    type: http\n    scheme: bearer\n    bearerFormat: WPI API key\n    description: |\n      Send the API key as a bearer token on every request. Keys start with the prefix\n      \"wpi_live_\". Create and revoke keys from the dashboard at\n      https://worldpriceindex.org/dashboard/keys.\n    key_prefixes:\n      - wpi_live_\n    header: 'Authorization: Bearer <key>'\n    key_management_url: https://worldpriceindex.org/dashboard/keys\n    sources:\n      - openapi/worldpriceindex-org-openapi.yml\n      - https://worldpriceindex.org/docs/api\nnotes:\n  - 'Account scope: keys belong to an account; limits (monthly quota, per-minute burst) are per account and shared across every key on the account.'\n  - 'The free plan includes\
  \ 250 requests a month with no card required.'\n"
source_yaml_url: https://artifacts.apis.io/worldpriceindex-org/authentication/worldpriceindex-org-authentication.yml
summary_line: http · 1 scheme
tags:
- Economic Data
- Exchange Rates
- Inflation
- Prices
- Commodities
- Energy
- Interest Rates
- GDP
- Country Data
---
