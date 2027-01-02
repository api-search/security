---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tmdb-account-api-openapi.yml
  format: yaml
  label: The Movie Database Account API
  slug: tmdb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-account-api-openapi.yml
- filename: tmdb-authentication-api-openapi.yml
  format: yaml
  label: The Movie Database Authentication API
  slug: tmdb-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-authentication-api-openapi.yml
- filename: tmdb-certification-api-openapi.yml
  format: yaml
  label: The Movie Database Certification API
  slug: tmdb-certification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-certification-api-openapi.yml
- filename: tmdb-collection-api-openapi.yml
  format: yaml
  label: The Movie Database Collection API
  slug: tmdb-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-collection-api-openapi.yml
- filename: tmdb-company-api-openapi.yml
  format: yaml
  label: The Movie Database Company API
  slug: tmdb-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-company-api-openapi.yml
- filename: tmdb-configuration-api-openapi.yml
  format: yaml
  label: The Movie Database Configuration API
  slug: tmdb-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-configuration-api-openapi.yml
- filename: tmdb-credit-api-openapi.yml
  format: yaml
  label: The Movie Database Credit API
  slug: tmdb-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-credit-api-openapi.yml
- filename: tmdb-discover-api-openapi.yml
  format: yaml
  label: The Movie Database Discover API
  slug: tmdb-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-discover-api-openapi.yml
- filename: tmdb-find-api-openapi.yml
  format: yaml
  label: The Movie Database Find API
  slug: tmdb-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-find-api-openapi.yml
- filename: tmdb-genre-api-openapi.yml
  format: yaml
  label: The Movie Database Genre API
  slug: tmdb-genre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-genre-api-openapi.yml
- filename: tmdb-guest-session-api-openapi.yml
  format: yaml
  label: The Movie Database Guest Session API
  slug: tmdb-guest-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-guest-session-api-openapi.yml
- filename: tmdb-keyword-api-openapi.yml
  format: yaml
  label: The Movie Database Keyword API
  slug: tmdb-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-keyword-api-openapi.yml
- filename: tmdb-list-api-openapi.yml
  format: yaml
  label: The Movie Database List API
  slug: tmdb-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-list-api-openapi.yml
- filename: tmdb-movie-api-openapi.yml
  format: yaml
  label: The Movie Database Movie API
  slug: tmdb-movie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-movie-api-openapi.yml
- filename: tmdb-network-api-openapi.yml
  format: yaml
  label: The Movie Database Network API
  slug: tmdb-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-network-api-openapi.yml
- filename: tmdb-person-api-openapi.yml
  format: yaml
  label: The Movie Database Person API
  slug: tmdb-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-person-api-openapi.yml
- filename: tmdb-review-api-openapi.yml
  format: yaml
  label: The Movie Database Review API
  slug: tmdb-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-review-api-openapi.yml
- filename: tmdb-search-api-openapi.yml
  format: yaml
  label: The Movie Database Search API
  slug: tmdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-search-api-openapi.yml
- filename: tmdb-trending-api-openapi.yml
  format: yaml
  label: The Movie Database Trending API
  slug: tmdb-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-trending-api-openapi.yml
- filename: tmdb-tv-api-openapi.yml
  format: yaml
  label: The Movie Database Tv API
  slug: tmdb-tv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-tv-api-openapi.yml
- filename: tmdb-watch-api-openapi.yml
  format: yaml
  label: The Movie Database Watch API
  slug: tmdb-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-watch-api-openapi.yml
auth_types: []
description: Authentication schemes for TMDB API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: The Movie Database (TMDB) Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Movie Database (TMDB) declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: The Movie Database (TMDB)
provider_slug: tmdb
scheme_count: 3
schemes:
- evidence: Version 3 is controlled by either a single query parameter, `api_key`, or by using your access token as a `Bearer` token.
  location: query
  name: api_key
  type: apiKey
- evidence: This token is expected to be sent along as an `Authorization` header.
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
- evidence: User authentication is controlled with a `session_id` query parameter.
  location: query
  name: session_id
  type: apiKey
slug: tmdb-authentication
source_filename: tmdb-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.themoviedb.org/docs/authentication-application.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.themoviedb.org/docs/authentication-application.md\nsources:\n- https://developer.themoviedb.org/docs/authentication-application.md\n- https://developer.themoviedb.org/reference/authentication-create-session.md\n- https://developer.themoviedb.org/docs/authentication-application\n- https://developer.themoviedb.org/docs/authentication-user\ndescription: Authentication schemes for TMDB API\nschemes:\n- type: apiKey\n  name: api_key\n  evidence: Version 3 is controlled by either a single query parameter, `api_key`, or by using your access token as a `Bearer` token.\n  location: query\n- type: http-bearer\n  name: Authorization\n  evidence: This token is expected to be sent along as an `Authorization` header.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: session_id\n  evidence: User authentication is controlled with a `session_id` query parameter.\n\
  \  location: query\ndocs: https://developer.themoviedb.org/docs/authentication-application.md\n"
source_yaml_url: https://artifacts.apis.io/tmdb/authentication/tmdb-authentication.yml
summary_line: 3 schemes
tags:
- Catalog
- Discovery
- Entertainment
- Image
- Media
- Metadata
- Movies
- People
- Recommendations
- Reviews
- Search
- Streaming
- Trending
- TV
- Video
- Watch Providers
---
