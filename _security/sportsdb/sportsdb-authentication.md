---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sportsdb-events-api-openapi.yml
  format: yaml
  label: TheSportsDB Events API
  slug: sportsdb-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-events-api-openapi.yml
- filename: sportsdb-leagues-api-openapi.yml
  format: yaml
  label: TheSportsDB Leagues API
  slug: sportsdb-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-leagues-api-openapi.yml
- filename: sportsdb-livescores-api-openapi.yml
  format: yaml
  label: TheSportsDB Livescores API
  slug: sportsdb-livescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-livescores-api-openapi.yml
- filename: sportsdb-lookup-api-openapi.yml
  format: yaml
  label: TheSportsDB Lookup API
  slug: sportsdb-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-lookup-api-openapi.yml
- filename: sportsdb-players-api-openapi.yml
  format: yaml
  label: TheSportsDB Players API
  slug: sportsdb-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-players-api-openapi.yml
- filename: sportsdb-search-api-openapi.yml
  format: yaml
  label: TheSportsDB Search API
  slug: sportsdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-search-api-openapi.yml
- filename: sportsdb-teams-api-openapi.yml
  format: yaml
  label: TheSportsDB Teams API
  slug: sportsdb-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-teams-api-openapi.yml
- filename: sportsdb-lists-api-openapi.yml
  format: yaml
  label: TheSportsDB Lists API
  slug: sportsdb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-lists-api-openapi.yml
- filename: sportsdb-seasons-api-openapi.yml
  format: yaml
  label: TheSportsDB Seasons API
  slug: sportsdb-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-seasons-api-openapi.yml
- filename: sportsdb-v2-api-all-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API All API
  slug: sportsdb-v2-api-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-all-api-openapi.yml
- filename: sportsdb-v2-api-filter-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Filter API
  slug: sportsdb-v2-api-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-filter-api-openapi.yml
- filename: sportsdb-v2-api-list-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API List API
  slug: sportsdb-v2-api-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-list-api-openapi.yml
- filename: sportsdb-v2-api-livescores-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Livescores API
  slug: sportsdb-v2-api-livescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-livescores-api-openapi.yml
- filename: sportsdb-v2-api-lookup-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Lookup API
  slug: sportsdb-v2-api-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-lookup-api-openapi.yml
- filename: sportsdb-v2-api-schedule-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Schedule API
  slug: sportsdb-v2-api-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-schedule-api-openapi.yml
- filename: sportsdb-v2-api-search-api-openapi.yml
  format: yaml
  label: TheSportsDB V2 API Search API
  slug: sportsdb-v2-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsdb/openapi/sportsdb-v2-api-search-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TheSportsDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: TheSportsDB secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TheSportsDB
provider_slug: sportsdb
scheme_count: 1
schemes:
- description: Premium V2 API key supplied in the X-API-KEY request header.
  in: header
  name: ApiKeyHeader
  parameter: X-API-KEY
  sources:
  - openapi/sportsdb-openapi.yml
  type: apiKey
slug: sportsdb-authentication
source_filename: sportsdb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/sportsdb-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: Premium V2 API key supplied in the X-API-KEY request header.\n  sources:\n  - openapi/sportsdb-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sportsdb/authentication/sportsdb-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Sports
- Sports Data
- Team
- Player
- Event
---
