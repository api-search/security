---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: brewmark-io-adaptation-api-openapi.yml
  format: yaml
  label: BrewMark Adaptation API
  slug: brewmark-io-adaptation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-adaptation-api-openapi.yml
- filename: brewmark-io-auth-api-openapi.yml
  format: yaml
  label: BrewMark Auth API
  slug: brewmark-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-auth-api-openapi.yml
- filename: brewmark-io-brew-logs-api-openapi.yml
  format: yaml
  label: BrewMark Brew Logs API
  slug: brewmark-io-brew-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-brew-logs-api-openapi.yml
- filename: brewmark-io-coffees-api-openapi.yml
  format: yaml
  label: BrewMark Coffees API
  slug: brewmark-io-coffees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-coffees-api-openapi.yml
- filename: brewmark-io-collections-api-openapi.yml
  format: yaml
  label: BrewMark Collections API
  slug: brewmark-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-collections-api-openapi.yml
- filename: brewmark-io-embed-api-openapi.yml
  format: yaml
  label: BrewMark Embed API
  slug: brewmark-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-embed-api-openapi.yml
- filename: brewmark-io-equipment-api-openapi.yml
  format: yaml
  label: BrewMark Equipment API
  slug: brewmark-io-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-equipment-api-openapi.yml
- filename: brewmark-io-following-api-openapi.yml
  format: yaml
  label: BrewMark Following API
  slug: brewmark-io-following-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-following-api-openapi.yml
- filename: brewmark-io-grinders-api-openapi.yml
  format: yaml
  label: BrewMark Grinders API
  slug: brewmark-io-grinders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-grinders-api-openapi.yml
- filename: brewmark-io-health-api-openapi.yml
  format: yaml
  label: BrewMark Health API
  slug: brewmark-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-health-api-openapi.yml
- filename: brewmark-io-keys-api-openapi.yml
  format: yaml
  label: BrewMark Keys API
  slug: brewmark-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-keys-api-openapi.yml
- filename: brewmark-io-measurements-api-openapi.yml
  format: yaml
  label: BrewMark Measurements API
  slug: brewmark-io-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-measurements-api-openapi.yml
- filename: brewmark-io-profiles-api-openapi.yml
  format: yaml
  label: BrewMark Profiles API
  slug: brewmark-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-profiles-api-openapi.yml
- filename: brewmark-io-ratings-api-openapi.yml
  format: yaml
  label: BrewMark Ratings API
  slug: brewmark-io-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-ratings-api-openapi.yml
- filename: brewmark-io-recipes-api-openapi.yml
  format: yaml
  label: BrewMark Recipes API
  slug: brewmark-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-recipes-api-openapi.yml
- filename: brewmark-io-roaster-portal-api-openapi.yml
  format: yaml
  label: BrewMark Roaster Portal API
  slug: brewmark-io-roaster-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-roaster-portal-api-openapi.yml
- filename: brewmark-io-roasters-api-openapi.yml
  format: yaml
  label: BrewMark Roasters API
  slug: brewmark-io-roasters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-roasters-api-openapi.yml
- filename: brewmark-io-tracking-api-openapi.yml
  format: yaml
  label: BrewMark Tracking API
  slug: brewmark-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-tracking-api-openapi.yml
- filename: brewmark-io-translate-api-openapi.yml
  format: yaml
  label: BrewMark Translate API
  slug: brewmark-io-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-translate-api-openapi.yml
- filename: brewmark-io-user-api-openapi.yml
  format: yaml
  label: BrewMark User API
  slug: brewmark-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmark-io/openapi/brewmark-io-user-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: BrewMark Authentication
name_suffix: Authentication
oauth_flows: []
overview: BrewMark secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BrewMark
provider_slug: brewmark-io
scheme_count: 2
schemes:
- description: JWT session cookie set after authentication
  in: cookie
  name: cookieAuth
  parameter: bm_session
  sources:
  - openapi/brewmark-io-app-api-openapi.yml
  type: apiKey
- description: 'An API key, sent as "Authorization: Bearer bm_live_…". Optional for lookups; request one with POST /keys.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/brewmark-io-protocol-api-openapi.yml
  type: http
slug: brewmark-io-authentication
source_filename: brewmark-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/brewmark-io-app-api-openapi.yml, openapi/brewmark-io-protocol-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: bm_session\n  description: JWT session cookie set after authentication\n  sources:\n  - openapi/brewmark-io-app-api-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'An API key, sent as \"Authorization: Bearer bm_live_…\". Optional for lookups;\n    request one with POST /keys.'\n  sources:\n  - openapi/brewmark-io-protocol-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/brewmark-io/authentication/brewmark-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Coffee
- Food and Beverage
- Grind Settings
- Recipes
- MCP
- Consumer App
- Embed
---
