---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pricefeed-online-catalog-api-openapi.yml
  format: yaml
  label: PriceFeed Catalog API
  slug: pricefeed-online-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-catalog-api-openapi.yml
- filename: pricefeed-online-cryptocompare-compatible-api-openapi.yml
  format: yaml
  label: PriceFeed Crypto Compare Compatible API
  slug: pricefeed-online-cryptocompare-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-cryptocompare-compatible-api-openapi.yml
- filename: pricefeed-online-data-quality-api-openapi.yml
  format: yaml
  label: PriceFeed Data quality API
  slug: pricefeed-online-data-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-data-quality-api-openapi.yml
- filename: pricefeed-online-rates-api-openapi.yml
  format: yaml
  label: PriceFeed Rates API
  slug: pricefeed-online-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-rates-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PriceFeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: PriceFeed declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PriceFeed
provider_slug: pricefeed-online
scheme_count: 2
schemes:
- evidence: 'Authenticated request copy $ curl -H "X-API-Key: pf_live_..." "https://pricefeed.online/api/v1/rates/latest?base=BTC&quotes=USD,EUR,UAH"'
  header: X-API-Key
  how_to_obtain: Sign in and generate a free API key on the account page
  location: header
  name: X-API-Key
  type: apiKey
- evidence: The API is public right now — requests need no API key, token, or signature.
  name: public
  type: none
slug: pricefeed-online-authentication
source_filename: pricefeed-online-authentication.yml
source_heading: Authentication Profile
source_url: https://pricefeed.online/login
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pricefeed.online/login\nsources:\n- https://pricefeed.online/login\n- https://pricefeed.online/docs\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Authenticated request copy $ curl -H \"X-API-Key: pf_live_...\" \"https://pricefeed.online/api/v1/rates/latest?base=BTC&quotes=USD,EUR,UAH\"'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Sign in and generate a free API key on the account page\n- type: none\n  name: public\n  evidence: The API is public right now — requests need no API key, token, or signature.\ndocs: https://pricefeed.online/login\n"
source_yaml_url: https://artifacts.apis.io/pricefeed-online/authentication/pricefeed-online-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Fiat
- Price Data
---
