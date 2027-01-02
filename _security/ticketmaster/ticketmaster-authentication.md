---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: ticketmaster-availability-api-openapi.yml
  format: yaml
  label: Ticketmaster Availability API
  slug: ticketmaster-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-availability-api-openapi.yml
- filename: ticketmaster-offerings-api-openapi.yml
  format: yaml
  label: Ticketmaster Offerings API
  slug: ticketmaster-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-offerings-api-openapi.yml
- filename: ticketmaster-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Attractions API
  slug: ticketmaster-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-attractions-api-openapi.yml
- filename: ticketmaster-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Classifications API
  slug: ticketmaster-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-classifications-api-openapi.yml
- filename: ticketmaster-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Events API
  slug: ticketmaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-events-api-openapi.yml
- filename: ticketmaster-suggestions-api-openapi.yml
  format: yaml
  label: Ticketmaster Suggestions API
  slug: ticketmaster-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-suggestions-api-openapi.yml
- filename: ticketmaster-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Venues API
  slug: ticketmaster-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-venues-api-openapi.yml
- filename: live-nation-entertainment-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Attractions API
  slug: live-nation-entertainment-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-attractions-api-openapi.yml
- filename: live-nation-entertainment-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Classifications API
  slug: live-nation-entertainment-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-classifications-api-openapi.yml
- filename: live-nation-entertainment-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Events API
  slug: live-nation-entertainment-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-events-api-openapi.yml
- filename: live-nation-entertainment-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Venues API
  slug: live-nation-entertainment-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-venues-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ticketmaster Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ticketmaster secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ticketmaster
provider_slug: ticketmaster
scheme_count: 1
schemes:
- in: query
  name: ApiKeyQuery
  parameter: apikey
  sources:
  - openapi/ticketmaster-commerce-openapi.yml
  type: apiKey
slug: ticketmaster-authentication
source_filename: ticketmaster-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/ticketmaster-commerce-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: apikey\n  sources:\n  - openapi/ticketmaster-commerce-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ticketmaster/authentication/ticketmaster-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Commerce
- Concerts
- Entertainment
- Event
- Sports
- Ticketing
- Venues
---
