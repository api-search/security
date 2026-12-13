---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rentcast-avm-api-openapi.yml
  format: yaml
  label: RentCast Avm API
  slug: rentcast-avm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-avm-api-openapi.yml
- filename: rentcast-listings-api-openapi.yml
  format: yaml
  label: RentCast Listings API
  slug: rentcast-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-listings-api-openapi.yml
- filename: rentcast-markets-api-openapi.yml
  format: yaml
  label: RentCast Markets API
  slug: rentcast-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-markets-api-openapi.yml
- filename: rentcast-properties-api-openapi.yml
  format: yaml
  label: RentCast Properties API
  slug: rentcast-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentcast/openapi/rentcast-properties-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RentCast Authentication
name_suffix: Authentication
oauth_flows: []
overview: RentCast secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RentCast
provider_slug: rentcast
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - https://developers.rentcast.io/openapi/rentcast-api.json
  - https://developers.rentcast.io/reference/authentication
  type: apiKey
slug: rentcast-authentication
source_filename: rentcast-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://developers.rentcast.io/reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - https://developers.rentcast.io/openapi/rentcast-api.json\n  - https://developers.rentcast.io/reference/authentication\ndocs: https://developers.rentcast.io/reference/authentication\nnote: API key sent in the X-Api-Key request header (not a bearer token); keys are managed at https://app.rentcast.io/app/api.\n  Confirmed against the canonical OpenAPI (ApiKeyAuth) and the authentication docs page.\n"
source_yaml_url: https://artifacts.apis.io/rentcast/authentication/rentcast-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Real Estate
- Property Data
- Valuation
- Rental Market
- AVM
---
