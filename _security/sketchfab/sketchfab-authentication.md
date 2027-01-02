---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sketchfab-download-api-openapi.yml
  format: yaml
  label: Sketchfab Download API
  slug: sketchfab-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-download-api-openapi.yml
- filename: sketchfab-bookmarks-api-openapi.yml
  format: yaml
  label: Sketchfab Bookmarks API
  slug: sketchfab-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-bookmarks-api-openapi.yml
- filename: sketchfab-categories-api-openapi.yml
  format: yaml
  label: Sketchfab Categories API
  slug: sketchfab-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-categories-api-openapi.yml
- filename: sketchfab-collections-api-openapi.yml
  format: yaml
  label: Sketchfab Collections API
  slug: sketchfab-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-collections-api-openapi.yml
- filename: sketchfab-comments-api-openapi.yml
  format: yaml
  label: Sketchfab Comments API
  slug: sketchfab-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-comments-api-openapi.yml
- filename: sketchfab-likes-api-openapi.yml
  format: yaml
  label: Sketchfab Likes API
  slug: sketchfab-likes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-likes-api-openapi.yml
- filename: sketchfab-models-api-openapi.yml
  format: yaml
  label: Sketchfab Models API
  slug: sketchfab-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-models-api-openapi.yml
- filename: sketchfab-orgs-api-openapi.yml
  format: yaml
  label: Sketchfab Orgs API
  slug: sketchfab-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-orgs-api-openapi.yml
- filename: sketchfab-search-api-openapi.yml
  format: yaml
  label: Sketchfab Search API
  slug: sketchfab-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-search-api-openapi.yml
- filename: sketchfab-tags-api-openapi.yml
  format: yaml
  label: Sketchfab Tags API
  slug: sketchfab-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-tags-api-openapi.yml
- filename: sketchfab-users-api-openapi.yml
  format: yaml
  label: Sketchfab Users API
  slug: sketchfab-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-users-api-openapi.yml
- filename: sketchfab-o-embed-api-openapi.yml
  format: yaml
  label: Sketchfab o Embed API
  slug: sketchfab-o-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-o-embed-api-openapi.yml
- filename: sketchfab-oauth-api-openapi.yml
  format: yaml
  label: Sketchfab O Auth API
  slug: sketchfab-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-oauth-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sketchfab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sketchfab declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sketchfab
provider_slug: sketchfab
scheme_count: 2
schemes:
- authorizationUrl: https://sketchfab.com/oauth2/authorize/
  flow: implicit
  scopes: {}
  type: oauth2
- description: 'Token authentication using API Token: Authorization: Token {TOKEN}'
  in: header
  name: Authorization
  type: apiKey
slug: sketchfab-authentication
source_filename: sketchfab-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: searched\nsource: https://sketchfab.com/developers/oauth\nschemes:\n  - type: oauth2\n    flow: implicit\n    authorizationUrl: https://sketchfab.com/oauth2/authorize/\n    scopes: {}\n  - type: apiKey\n    name: Authorization\n    in: header\n    description: 'Token authentication using API Token: Authorization: Token {TOKEN}'\n"
source_yaml_url: https://artifacts.apis.io/sketchfab/authentication/sketchfab-authentication.yml
summary_line: 2 schemes
tags:
- 3D
- Models
- Marketplace
- Viewer
- WebGL
- glTF
- Augmented Reality
- Virtual Reality
- Creative
- Epic Games
---
