---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tavernfinder-com-activities-api-openapi.yml
  format: yaml
  label: Tavern Finder Activities API
  slug: tavernfinder-com-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-activities-api-openapi.yml
- filename: tavernfinder-com-auth-api-openapi.yml
  format: yaml
  label: Tavern Finder Auth API
  slug: tavernfinder-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-auth-api-openapi.yml
- filename: tavernfinder-com-games-bgg-api-openapi.yml
  format: yaml
  label: Tavern Finder Games Bgg API
  slug: tavernfinder-com-games-bgg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-games-bgg-api-openapi.yml
- filename: tavernfinder-com-geo-api-openapi.yml
  format: yaml
  label: Tavern Finder Geo API
  slug: tavernfinder-com-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-geo-api-openapi.yml
- filename: tavernfinder-com-users-api-openapi.yml
  format: yaml
  label: Tavern Finder Users API
  slug: tavernfinder-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-users-api-openapi.yml
- filename: tavernfinder-com-venues-api-openapi.yml
  format: yaml
  label: Tavern Finder Venues API
  slug: tavernfinder-com-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-venues-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tavern Finder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tavern Finder secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tavern Finder
provider_slug: tavernfinder-com
scheme_count: 1
schemes:
- description: Either a short-lived JWT access token (issued by /auth/login) for interactive users, or an opaque personal access token of the form `tf_pat_<32 hex>` minted at https://tavernfinder.com/profile/tokens. Write endpoints check the PAT's scopes (`write:rsvp`, `write:create_event`, `write:profile`); JWT requests have all scopes implicitly.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/tavernfinder-com-openapi.json
  type: http
slug: tavernfinder-com-authentication
source_filename: tavernfinder-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/tavernfinder-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Either a short-lived JWT access token (issued by /auth/login) for interactive\n    users, or an opaque personal access token of the form `tf_pat_<32 hex>` minted at https://tavernfinder.com/profile/tokens.\n    Write endpoints check the PAT's scopes (`write:rsvp`, `write:create_event`, `write:profile`);\n    JWT requests have all scopes implicitly.\n  sources:\n  - openapi/tavernfinder-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tavernfinder-com/authentication/tavernfinder-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Gaming Events
- Tabletop Games
- Local Community
- Card Games
---
