---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tuneping-com-account-api-openapi.yml
  format: yaml
  label: Tuneping Account API
  slug: tuneping-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-account-api-openapi.yml
- filename: tuneping-com-artists-api-openapi.yml
  format: yaml
  label: Tuneping Artists API
  slug: tuneping-com-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-artists-api-openapi.yml
- filename: tuneping-com-charts-api-openapi.yml
  format: yaml
  label: Tuneping Charts API
  slug: tuneping-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-charts-api-openapi.yml
- filename: tuneping-com-health-api-openapi.yml
  format: yaml
  label: Tuneping Health API
  slug: tuneping-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-health-api-openapi.yml
- filename: tuneping-com-history-api-openapi.yml
  format: yaml
  label: Tuneping History API
  slug: tuneping-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-history-api-openapi.yml
- filename: tuneping-com-now-playing-api-openapi.yml
  format: yaml
  label: Tuneping Now Playing API
  slug: tuneping-com-now-playing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-now-playing-api-openapi.yml
- filename: tuneping-com-search-api-openapi.yml
  format: yaml
  label: Tuneping Search API
  slug: tuneping-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-search-api-openapi.yml
- filename: tuneping-com-stations-api-openapi.yml
  format: yaml
  label: Tuneping Stations API
  slug: tuneping-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-stations-api-openapi.yml
- filename: tuneping-com-stream-api-openapi.yml
  format: yaml
  label: Tuneping Stream API
  slug: tuneping-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-stream-api-openapi.yml
- filename: tuneping-com-tracks-api-openapi.yml
  format: yaml
  label: Tuneping Tracks API
  slug: tuneping-com-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-tracks-api-openapi.yml
- filename: tuneping-com-webhooks-api-openapi.yml
  format: yaml
  label: Tuneping Webhooks API
  slug: tuneping-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-webhooks-api-openapi.yml
- filename: tuneping-com-wishlists-api-openapi.yml
  format: yaml
  label: Tuneping Wishlists API
  slug: tuneping-com-wishlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-wishlists-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Tuneping Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tuneping secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tuneping
provider_slug: tuneping-com
scheme_count: 2
schemes:
- description: 'Authorization: Bearer tp_live_… (or tp_test_…)'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/tuneping-com-openapi.yaml
  type: http
- in: header
  name: headerKey
  parameter: X-Api-Key
  sources:
  - openapi/tuneping-com-openapi.yaml
  type: apiKey
slug: tuneping-com-authentication
source_filename: tuneping-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/tuneping-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer tp_live_… (or tp_test_…)'\n  sources:\n  - openapi/tuneping-com-openapi.yaml\n- name: headerKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/tuneping-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/tuneping-com/authentication/tuneping-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Internet Radio
- Airplay Search
- Play History
- Wishlist Alerts
- Music Metadata
---
