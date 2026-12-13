---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: freightos-fax-airline-specific-api-openapi.yml
  format: yaml
  label: Freightos FAX Airline Specific API
  slug: freightos-fax-airline-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-airline-specific-api-openapi.yml
- filename: freightos-fax-airlines-specific-api-openapi.yml
  format: yaml
  label: Freightos FAX Airlines Specific API
  slug: freightos-fax-airlines-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-airlines-specific-api-openapi.yml
- filename: freightos-fax-api-openapi.yml
  format: yaml
  label: Freightos Fax API
  slug: freightos-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-api-openapi.yml
- filename: freightos-fax-apis-api-openapi.yml
  format: yaml
  label: Freightos FAX APIs API
  slug: freightos-fax-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-apis-api-openapi.yml
- filename: freightos-fbx-apis-api-openapi.yml
  format: yaml
  label: Freightos FBX APIs API
  slug: freightos-fbx-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fbx-apis-api-openapi.yml
- filename: freightos-market-updates-api-openapi.yml
  format: yaml
  label: Freightos Market Updates API
  slug: freightos-market-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-market-updates-api-openapi.yml
- filename: freightos-my-routes-api-openapi.yml
  format: yaml
  label: Freightos MY ROUTES API
  slug: freightos-my-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-my-routes-api-openapi.yml
- filename: freightos-price-forecast-api-openapi.yml
  format: yaml
  label: Freightos Price Forecast API
  slug: freightos-price-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-price-forecast-api-openapi.yml
- filename: freightos-price-stats-api-openapi.yml
  format: yaml
  label: Freightos Price Stats API
  slug: freightos-price-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-price-stats-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Freightos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Freightos secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Freightos
provider_slug: freightos
scheme_count: 2
schemes:
- description: Your API key (recommended)
  in: header
  name: ApiKeyAuth
  parameter: apikey
  sources:
  - openapi/freightos-price-forecast-api-openapi.yml
  - openapi/freightos-price-stats-api-openapi.yml
  type: apiKey
- description: Your API secret key (required)
  in: header
  name: SecretKeyAuth
  parameter: secret-key
  sources:
  - openapi/freightos-price-forecast-api-openapi.yml
  - openapi/freightos-price-stats-api-openapi.yml
  type: apiKey
slug: freightos-authentication
source_filename: freightos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/freightos-price-forecast-api-openapi.yml, openapi/freightos-price-stats-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: apikey\n  description: Your API key (recommended)\n  sources:\n  - openapi/freightos-price-forecast-api-openapi.yml\n  - openapi/freightos-price-stats-api-openapi.yml\n- name: SecretKeyAuth\n  type: apiKey\n  in: header\n  parameter: secret-key\n  description: Your API secret key (required)\n  sources:\n  - openapi/freightos-price-forecast-api-openapi.yml\n  - openapi/freightos-price-stats-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/freightos/authentication/freightos-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Freight
- Logistics
- Shipping
- Freight Marketplace
- Air Cargo
- Ocean Freight
- Rates
- Booking
---
