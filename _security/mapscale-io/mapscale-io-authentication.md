---
anonymous_access: false
api_key_in:
- cookie
- header
- query
api_specs:
- filename: mapscale-io-addresses-api-openapi.yml
  format: yaml
  label: MapScale Addresses API
  slug: mapscale-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-addresses-api-openapi.yml
- filename: mapscale-io-analysis-api-openapi.yml
  format: yaml
  label: MapScale Analysis API
  slug: mapscale-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-analysis-api-openapi.yml
- filename: mapscale-io-assets-api-openapi.yml
  format: yaml
  label: MapScale Assets API
  slug: mapscale-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-assets-api-openapi.yml
- filename: mapscale-io-assistant-api-openapi.yml
  format: yaml
  label: MapScale Assistant API
  slug: mapscale-io-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-assistant-api-openapi.yml
- filename: mapscale-io-catalog-api-openapi.yml
  format: yaml
  label: MapScale Catalog API
  slug: mapscale-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-catalog-api-openapi.yml
- filename: mapscale-io-datasets-api-openapi.yml
  format: yaml
  label: MapScale Datasets API
  slug: mapscale-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-datasets-api-openapi.yml
- filename: mapscale-io-environmental-api-openapi.yml
  format: yaml
  label: MapScale Environmental API
  slug: mapscale-io-environmental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-environmental-api-openapi.yml
- filename: mapscale-io-fonts-api-openapi.yml
  format: yaml
  label: MapScale Fonts API
  slug: mapscale-io-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-fonts-api-openapi.yml
- filename: mapscale-io-geocode-api-openapi.yml
  format: yaml
  label: MapScale Geocode API
  slug: mapscale-io-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-geocode-api-openapi.yml
- filename: mapscale-io-growth-api-openapi.yml
  format: yaml
  label: MapScale Growth API
  slug: mapscale-io-growth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-growth-api-openapi.yml
- filename: mapscale-io-health-api-openapi.yml
  format: yaml
  label: MapScale Health API
  slug: mapscale-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-health-api-openapi.yml
- filename: mapscale-io-newsroom-api-openapi.yml
  format: yaml
  label: MapScale Newsroom API
  slug: mapscale-io-newsroom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-newsroom-api-openapi.yml
- filename: mapscale-io-places-api-openapi.yml
  format: yaml
  label: MapScale Places API
  slug: mapscale-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-places-api-openapi.yml
- filename: mapscale-io-public-atlas-api-openapi.yml
  format: yaml
  label: MapScale Public Atlas API
  slug: mapscale-io-public-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-public-atlas-api-openapi.yml
- filename: mapscale-io-routing-api-openapi.yml
  format: yaml
  label: MapScale Routing API
  slug: mapscale-io-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-routing-api-openapi.yml
- filename: mapscale-io-saved-styles-api-openapi.yml
  format: yaml
  label: MapScale Saved Styles API
  slug: mapscale-io-saved-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-saved-styles-api-openapi.yml
- filename: mapscale-io-sprites-api-openapi.yml
  format: yaml
  label: MapScale Sprites API
  slug: mapscale-io-sprites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-sprites-api-openapi.yml
- filename: mapscale-io-static-api-openapi.yml
  format: yaml
  label: MapScale Static API
  slug: mapscale-io-static-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-static-api-openapi.yml
- filename: mapscale-io-styles-api-openapi.yml
  format: yaml
  label: MapScale Styles API
  slug: mapscale-io-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-styles-api-openapi.yml
- filename: mapscale-io-tiles-api-openapi.yml
  format: yaml
  label: MapScale Tiles API
  slug: mapscale-io-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapscale-io/openapi/mapscale-io-tiles-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: MapScale Authentication
name_suffix: Authentication
oauth_flows: []
overview: MapScale secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MapScale
provider_slug: mapscale-io
scheme_count: 5
schemes:
- in: header
  name: xApiKey
  parameter: X-API-Key
  sources:
  - openapi/mapscale-io-openapi.yml
  type: apiKey
- in: header
  name: xMapscaleKey
  parameter: X-MapScale-Key
  sources:
  - openapi/mapscale-io-openapi.yml
  type: apiKey
- name: bearer
  scheme: Bearer
  sources:
  - openapi/mapscale-io-openapi.yml
  type: http
- in: query
  name: queryKey
  parameter: key
  sources:
  - openapi/mapscale-io-openapi.yml
  type: apiKey
- in: cookie
  name: consoleSession
  parameter: better-auth.session_token
  sources:
  - openapi/mapscale-io-openapi.yml
  type: apiKey
slug: mapscale-io-authentication
source_filename: mapscale-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mapscale.io/docs/en/start/api-keys\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\n  - query\nschemes:\n- name: xApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/mapscale-io-openapi.yml\n- name: xMapscaleKey\n  type: apiKey\n  in: header\n  parameter: X-MapScale-Key\n  sources:\n  - openapi/mapscale-io-openapi.yml\n- name: bearer\n  type: http\n  scheme: Bearer\n  sources:\n  - openapi/mapscale-io-openapi.yml\n- name: queryKey\n  type: apiKey\n  in: query\n  parameter: key\n  sources:\n  - openapi/mapscale-io-openapi.yml\n- name: consoleSession\n  type: apiKey\n  in: cookie\n  parameter: better-auth.session_token\n  sources:\n  - openapi/mapscale-io-openapi.yml\ndocs: https://mapscale.io/docs/en/start/api-keys\nderived_from: openapi/mapscale-io-openapi.yml\nkey_types:\n- prefix: pk_\n  name: publishable\n  use: web and mobile clients; should be origin-\
  \ or app-restricted\n  products: tiles, styles, fonts, autocomplete (including place details) and static maps\n- prefix: sk_\n  name: secret\n  use: server only; never in a client bundle\n  products: every billable product including geocode, reverse, route, matrix and isochrone, plus the account console\n- prefix: pk_test\n  name: trial publishable test key\n  use: issued unauthenticated by POST /v1/trial-key\n  products: tiles, autocomplete and static maps\nguidance:\n  server: Send X-MapScale-Key from server code.\n  browser: Send the publishable key as ?key= (or via MapLibre transformRequest) because custom headers trigger a CORS preflight.\n  '401': no valid key reached the API\n  '403': the key is valid but the product, origin or environment is not allowed\nno_key_required:\n- /v1/health\n- /v1/status\n- /openapi.json\noauth_protected_resource:\n  url: https://api.mapscale.io/.well-known/oauth-protected-resource\n  http_status: 200\n  authorization_servers:\n  - https://mapscale.io\n\
  \  note: Served document; the docs describe API-key authentication, not an OAuth flow for API access.\n"
source_yaml_url: https://artifacts.apis.io/mapscale-io/authentication/mapscale-io-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- Maps
- Geocoding
- Routing
- Geospatial
- Thailand
- Location Data
- Vector Tiles
- MCP
---
