---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: parksby-io-occupancy-api-openapi.yml
  format: yaml
  label: Parksby Occupancy API
  slug: parksby-io-occupancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parksby-io/openapi/parksby-io-occupancy-api-openapi.yml
- filename: parksby-io-reservations-api-openapi.yml
  format: yaml
  label: Parksby Reservations API
  slug: parksby-io-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parksby-io/openapi/parksby-io-reservations-api-openapi.yml
- filename: parksby-io-search-api-openapi.yml
  format: yaml
  label: Parksby Search API
  slug: parksby-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parksby-io/openapi/parksby-io-search-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Parksby Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parksby secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Parksby
provider_slug: parksby-io
scheme_count: 2
schemes:
- description: 'pbk_… key: occupancy keys from Spaces → API keys; publisher keys from contact@parksby.io.'
  name: parksbyKey
  scheme: bearer
  sources:
  - openapi/parksby-io-openapi.yml
  type: http
- description: HMAC-SHA256 request signing; see the Reservations API guide.
  in: header
  name: parksbyHmac
  parameter: X-Parksby-Signature
  sources:
  - openapi/parksby-io-openapi.yml
  type: apiKey
slug: parksby-io-authentication
source_filename: parksby-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/parksby-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: parksbyKey\n  type: http\n  scheme: bearer\n  description: 'pbk_… key: occupancy keys from Spaces → API keys; publisher keys from contact@parksby.io.'\n  sources:\n  - openapi/parksby-io-openapi.yml\n- name: parksbyHmac\n  type: apiKey\n  in: header\n  parameter: X-Parksby-Signature\n  description: HMAC-SHA256 request signing; see the Reservations API guide.\n  sources:\n  - openapi/parksby-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/parksby-io/authentication/parksby-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Parking
- Mobility
- Transportation
- Smart Cities
- EV Charging
- Reservations
- Webhook
- MCP
- Kenya
---
