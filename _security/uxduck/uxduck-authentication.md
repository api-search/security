---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uxduck-accounts-api-openapi.yml
  format: yaml
  label: UXDuck Accounts API
  slug: uxduck-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-accounts-api-openapi.yml
- filename: uxduck-computers-api-openapi.yml
  format: yaml
  label: UXDuck Computers API
  slug: uxduck-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-computers-api-openapi.yml
- filename: uxduck-feedback-api-openapi.yml
  format: yaml
  label: UXDuck Feedback API
  slug: uxduck-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-feedback-api-openapi.yml
- filename: uxduck-flight-shares-api-openapi.yml
  format: yaml
  label: UXDuck Flight shares API
  slug: uxduck-flight-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-flight-shares-api-openapi.yml
- filename: uxduck-flights-api-openapi.yml
  format: yaml
  label: UXDuck Flights API
  slug: uxduck-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-flights-api-openapi.yml
- filename: uxduck-hosted-model-api-openapi.yml
  format: yaml
  label: UXDuck Hosted model API
  slug: uxduck-hosted-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-hosted-model-api-openapi.yml
- filename: uxduck-maps-api-openapi.yml
  format: yaml
  label: UXDuck Maps API
  slug: uxduck-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-maps-api-openapi.yml
- filename: uxduck-media-api-openapi.yml
  format: yaml
  label: UXDuck Media API
  slug: uxduck-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-media-api-openapi.yml
- filename: uxduck-places-api-openapi.yml
  format: yaml
  label: UXDuck Places API
  slug: uxduck-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-places-api-openapi.yml
- filename: uxduck-plugins-api-openapi.yml
  format: yaml
  label: UXDuck Plugins API
  slug: uxduck-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-plugins-api-openapi.yml
- filename: uxduck-service-api-openapi.yml
  format: yaml
  label: UXDuck Service API
  slug: uxduck-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-service-api-openapi.yml
- filename: uxduck-shared-conversations-api-openapi.yml
  format: yaml
  label: UXDuck Shared conversations API
  slug: uxduck-shared-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-shared-conversations-api-openapi.yml
- filename: uxduck-simulation-api-openapi.yml
  format: yaml
  label: UXDuck Simulation API
  slug: uxduck-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-simulation-api-openapi.yml
- filename: uxduck-speech-api-openapi.yml
  format: yaml
  label: UXDuck Speech API
  slug: uxduck-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-speech-api-openapi.yml
- filename: uxduck-sync-api-openapi.yml
  format: yaml
  label: UXDuck Sync API
  slug: uxduck-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-sync-api-openapi.yml
- filename: uxduck-updates-api-openapi.yml
  format: yaml
  label: UXDuck Updates API
  slug: uxduck-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-updates-api-openapi.yml
- filename: uxduck-watch-links-api-openapi.yml
  format: yaml
  label: UXDuck Watch links API
  slug: uxduck-watch-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-watch-links-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: UXDuck Authentication
name_suffix: Authentication
oauth_flows: []
overview: UXDuck secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: UXDuck
provider_slug: uxduck
scheme_count: 1
schemes:
- description: The token from the set-auth-token header after signing in.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/uxduck-openapi.yml
  type: http
slug: uxduck-authentication
source_filename: uxduck-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/uxduck-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: The token from the set-auth-token header after signing in.\n  sources:\n  - openapi/uxduck-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/uxduck/authentication/uxduck-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Drones
- Ardu Pilot
- Ground Control Station
- Robotics
- Flight Testing
- Simulation
- MCP
- Developer Tools
---
