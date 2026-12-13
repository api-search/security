---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xp-tickets-balance-api-openapi.yml
  format: yaml
  label: XP Balance API
  slug: xp-tickets-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-balance-api-openapi.yml
- filename: xp-tickets-bids-api-openapi.yml
  format: yaml
  label: XP Bids API
  slug: xp-tickets-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-bids-api-openapi.yml
- filename: xp-tickets-events-api-openapi.yml
  format: yaml
  label: XP Events API
  slug: xp-tickets-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-events-api-openapi.yml
- filename: xp-tickets-health-api-openapi.yml
  format: yaml
  label: XP Health API
  slug: xp-tickets-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-health-api-openapi.yml
- filename: xp-tickets-listings-api-openapi.yml
  format: yaml
  label: XP Listings API
  slug: xp-tickets-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-listings-api-openapi.yml
- filename: xp-tickets-performers-api-openapi.yml
  format: yaml
  label: XP Performers API
  slug: xp-tickets-performers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-performers-api-openapi.yml
- filename: xp-tickets-request-for-bids-api-openapi.yml
  format: yaml
  label: XP Request For Bids API
  slug: xp-tickets-request-for-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-request-for-bids-api-openapi.yml
- filename: xp-tickets-tickets-api-openapi.yml
  format: yaml
  label: XP Tickets API
  slug: xp-tickets-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-tickets-api-openapi.yml
- filename: xp-tickets-venues-api-openapi.yml
  format: yaml
  label: XP Venues API
  slug: xp-tickets-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xp-tickets/openapi/xp-tickets-venues-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: XP Authentication
name_suffix: Authentication
oauth_flows: []
overview: XP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: XP
provider_slug: xp-tickets
scheme_count: 1
schemes:
- bearerFormat: API key
  name: bearer_auth
  scheme: bearer
  sources:
  - openapi/xp-tickets-openapi.yml
  type: http
slug: xp-tickets-authentication
source_filename: xp-tickets-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xp-tickets-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer_auth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  sources:\n  - openapi/xp-tickets-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/xp-tickets/authentication/xp-tickets-authentication.yml
summary_line: http · 1 scheme
tags:
- Ticketing
- Marketplace
- Event
- Fans
- Transparency
---
