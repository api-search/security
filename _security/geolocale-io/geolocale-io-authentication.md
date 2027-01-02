---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: geolocale-io-cities-api-openapi.yml
  format: yaml
  label: GeoLocale Cities API
  slug: geolocale-io-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geolocale-io/openapi/geolocale-io-cities-api-openapi.yml
- filename: geolocale-io-compare-api-openapi.yml
  format: yaml
  label: GeoLocale Compare API
  slug: geolocale-io-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geolocale-io/openapi/geolocale-io-compare-api-openapi.yml
- filename: geolocale-io-neighborhood-api-openapi.yml
  format: yaml
  label: GeoLocale Neighborhood API
  slug: geolocale-io-neighborhood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geolocale-io/openapi/geolocale-io-neighborhood-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: GeoLocale Authentication
name_suffix: Authentication
oauth_flows: []
overview: GeoLocale secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GeoLocale
provider_slug: geolocale-io
scheme_count: 2
schemes:
- description: Optional. A key issued by GeoLocale gives its own hourly allowance in place of the shared one per address. It does not change what is returned.
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/geolocale-io-openapi.yml
  type: apiKey
- bearerFormat: gl_...
  description: 'The same key, sent as Authorization: Bearer <key>.'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/geolocale-io-openapi.yml
  type: http
slug: geolocale-io-authentication
source_filename: geolocale-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/geolocale-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Optional. A key issued by GeoLocale gives its own hourly allowance in place of\n    the shared one per address. It does not change what is returned.\n  sources:\n  - openapi/geolocale-io-openapi.yml\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: gl_...\n  description: 'The same key, sent as Authorization: Bearer <key>.'\n  sources:\n  - openapi/geolocale-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/geolocale-io/authentication/geolocale-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Neighborhoods
- Geospatial
- OpenStreetMap
- Real Estate
- Relocation
- Points of Interest
- MCP
---
