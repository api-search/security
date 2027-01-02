---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: the-open-movie-database-search-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search API
  slug: the-open-movie-database-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-api-openapi.yml
- filename: the-open-movie-database-search-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search Parameter API
  slug: the-open-movie-database-search-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-parameter-api-openapi.yml
- filename: the-open-movie-database-title-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Title Parameter API
  slug: the-open-movie-database-title-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-title-parameter-api-openapi.yml
- filename: the-open-movie-database-id-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database ID Parameter API
  slug: the-open-movie-database-id-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-id-parameter-api-openapi.yml
- filename: the-open-movie-database-movies-api-openapi.yml
  format: yaml
  label: The Open Movie Database Movies API
  slug: the-open-movie-database-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-movies-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: The Open Movie Database Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Open Movie Database secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The Open Movie Database
provider_slug: the-open-movie-database
scheme_count: 1
schemes:
- in: query
  name: apiKey
  parameter: apikey
  sources:
  - openapi/the-open-movie-database-openapi.yml
  type: apiKey
slug: the-open-movie-database-authentication
source_filename: the-open-movie-database-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/the-open-movie-database-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: apikey\n  sources:\n  - openapi/the-open-movie-database-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/the-open-movie-database/authentication/the-open-movie-database-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Entertainment
- Movies
- Television
- IMDb
- Metadata
- Video
- Public APIs
- Ratings
- Posters
- Open Data
---
