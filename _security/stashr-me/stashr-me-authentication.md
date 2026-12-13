---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stashr-me-account-api-openapi.yml
  format: yaml
  label: Stashr Account API
  slug: stashr-me-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-account-api-openapi.yml
- filename: stashr-me-bookmarks-api-openapi.yml
  format: yaml
  label: Stashr Bookmarks API
  slug: stashr-me-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-bookmarks-api-openapi.yml
- filename: stashr-me-collections-api-openapi.yml
  format: yaml
  label: Stashr Collections API
  slug: stashr-me-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-collections-api-openapi.yml
- filename: stashr-me-meta-api-openapi.yml
  format: yaml
  label: Stashr Meta API
  slug: stashr-me-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-meta-api-openapi.yml
- filename: stashr-me-search-api-openapi.yml
  format: yaml
  label: Stashr Search API
  slug: stashr-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-search-api-openapi.yml
- filename: stashr-me-stats-api-openapi.yml
  format: yaml
  label: Stashr Stats API
  slug: stashr-me-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-stats-api-openapi.yml
- filename: stashr-me-tags-api-openapi.yml
  format: yaml
  label: Stashr Tags API
  slug: stashr-me-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-tags-api-openapi.yml
auth_types: []
description: Authentication methods for Stashr API and MCP.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stashr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stashr declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stashr
provider_slug: stashr-me
scheme_count: 1
schemes:
- authorize_url: https://stashr.me/api/auth/oauth2/authorize
  evidence: 'Send it as a bearer token on every request:'
  flows:
  - authorization_code
  - refresh_token
  header: Authorization
  how_to_obtain: User authorizes via browser using the authorization URL, then exchanges the code at the token endpoint to receive a JWT access token (and optional refresh token).
  location: header
  name: OAuth 2.1
  scopes:
  - read
  - write
  - destructive
  - offline_access
  type: oauth2
slug: stashr-me-authentication
source_filename: stashr-me-authentication.yml
source_heading: Authentication Profile
source_url: https://stashr.me/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://stashr.me/auth.md\nsources:\n- https://stashr.me/auth.md\n- https://stashr.me/docs/quickstart.md\n- https://stashr.me/docs/quickstart\ndescription: Authentication methods for Stashr API and MCP.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Send it as a bearer token on every request:'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://stashr.me/api/auth/oauth2/authorize\n  scopes:\n  - read\n  - write\n  - destructive\n  - offline_access\n  how_to_obtain: User authorizes via browser using the authorization URL, then exchanges the code at the token endpoint to receive a JWT access\n    token (and optional refresh token).\ndocs: https://stashr.me/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/stashr-me/authentication/stashr-me-authentication.yml
summary_line: 1 scheme
tags:
- Bookmark Manager
- Artificial Intelligence
- Social Media
- Browser Extension
---
