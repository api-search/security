---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: apiskins-com-buy-orders-api-openapi.yml
  format: yaml
  label: API Skins Buy orders API
  slug: apiskins-com-buy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-buy-orders-api-openapi.yml
- filename: apiskins-com-items-api-openapi.yml
  format: yaml
  label: API Skins Items API
  slug: apiskins-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-items-api-openapi.yml
- filename: apiskins-com-offers-api-openapi.yml
  format: yaml
  label: API Skins Offers API
  slug: apiskins-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-offers-api-openapi.yml
- filename: apiskins-com-robot-for-dmarket-api-openapi.yml
  format: yaml
  label: API Skins Robot for DMarket API
  slug: apiskins-com-robot-for-dmarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-robot-for-dmarket-api-openapi.yml
- filename: apiskins-com-robot-for-market-csgo-com-api-openapi.yml
  format: yaml
  label: API Skins Robot for market.csgo.com API
  slug: apiskins-com-robot-for-market-csgo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-robot-for-market-csgo-com-api-openapi.yml
- filename: apiskins-com-sales-history-api-openapi.yml
  format: yaml
  label: API Skins Sales history API
  slug: apiskins-com-sales-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-sales-history-api-openapi.yml
- filename: apiskins-com-steam-inventory-api-openapi.yml
  format: yaml
  label: API Skins Steam inventory API
  slug: apiskins-com-steam-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-steam-inventory-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: API Skins Authentication
name_suffix: Authentication
oauth_flows: []
overview: API Skins secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: API Skins
provider_slug: apiskins-com
scheme_count: 1
schemes:
- in: header
  name: api_key
  parameter: X-API-KEY
  sources:
  - openapi/apiskins-com-openapi.yml
  type: apiKey
slug: apiskins-com-authentication
source_filename: apiskins-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/apiskins-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/apiskins-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/apiskins-com/authentication/apiskins-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- CS2
- Skin Trading
- Price Comparison
---
