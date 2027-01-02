---
anonymous_access: false
api_key_in: []
api_specs:
- filename: klupt-io-account-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Account API
  slug: klupt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-account-api-openapi.yml
- filename: klupt-io-audio-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Audio API
  slug: klupt-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-audio-api-openapi.yml
- filename: klupt-io-comments-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Comments API
  slug: klupt-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-comments-api-openapi.yml
- filename: klupt-io-hashtags-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Hashtags API
  slug: klupt-io-hashtags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-hashtags-api-openapi.yml
- filename: klupt-io-highlights-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Highlights API
  slug: klupt-io-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-highlights-api-openapi.yml
- filename: klupt-io-places-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Places API
  slug: klupt-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-places-api-openapi.yml
- filename: klupt-io-posts-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Posts API
  slug: klupt-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-posts-api-openapi.yml
- filename: klupt-io-search-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Search API
  slug: klupt-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-search-api-openapi.yml
- filename: klupt-io-stories-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Stories API
  slug: klupt-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-stories-api-openapi.yml
- filename: klupt-io-users-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Users API
  slug: klupt-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-users-api-openapi.yml
- filename: klupt-io-utilities-api-openapi.yml
  format: yaml
  label: Klupt Instagram API Utilities API
  slug: klupt-io-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klupt-io/openapi/klupt-io-utilities-api-openapi.yml
auth_types: []
description: Authentication methods for Klupt Instagram API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Klupt Instagram API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Klupt Instagram API declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Klupt Instagram API
provider_slug: klupt-io
scheme_count: 2
schemes:
- evidence: Authenticate Klupt API calls with an X-Api-Key header.
  header: X-Api-Key
  location: header
  name: X-Api-Key
  type: apiKey
- evidence: 'Auth: your Klupt API key in X-Api-Key: kd_live_… or Authorization: Bearer kd_live_…'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: klupt-io-authentication
source_filename: klupt-io-authentication.yml
source_heading: Authentication Profile
source_url: https://api.klupt.io/docs/authentication.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.klupt.io/docs/authentication.md\nsources:\n- https://api.klupt.io/docs/authentication.md\n- https://api.klupt.io/docs/authentication\n- https://api.klupt.io/docs/mcp\ndescription: Authentication methods for Klupt Instagram API\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: Authenticate Klupt API calls with an X-Api-Key header.\n  location: header\n  header: X-Api-Key\n- type: http-bearer\n  name: Bearer\n  evidence: 'Auth: your Klupt API key in X-Api-Key: kd_live_… or Authorization: Bearer kd_live_…'\n  location: header\n  header: Authorization\nnote: No OAuth2 flows are documented; OAuth2 is absent.\ndocs: https://api.klupt.io/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/klupt-io/authentication/klupt-io-authentication.yml
summary_line: 2 schemes
tags:
- Instagram
- Follow Tracker
- Alerts
- No-Login
---
