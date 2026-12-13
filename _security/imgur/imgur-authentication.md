---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: imgur-account-api-openapi.yml
  format: yaml
  label: Imgur Account API
  slug: imgur-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-account-api-openapi.yml
- filename: imgur-album-api-openapi.yml
  format: yaml
  label: Imgur Album API
  slug: imgur-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-album-api-openapi.yml
- filename: imgur-auth-api-openapi.yml
  format: yaml
  label: Imgur Auth API
  slug: imgur-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-auth-api-openapi.yml
- filename: imgur-comment-api-openapi.yml
  format: yaml
  label: Imgur Comment API
  slug: imgur-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-comment-api-openapi.yml
- filename: imgur-gallery-api-openapi.yml
  format: yaml
  label: Imgur Gallery API
  slug: imgur-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-gallery-api-openapi.yml
- filename: imgur-image-api-openapi.yml
  format: yaml
  label: Imgur Image API
  slug: imgur-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-image-api-openapi.yml
- filename: imgur-memegen-api-openapi.yml
  format: yaml
  label: Imgur Memegen API
  slug: imgur-memegen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-memegen-api-openapi.yml
- filename: imgur-notification-api-openapi.yml
  format: yaml
  label: Imgur Notification API
  slug: imgur-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-notification-api-openapi.yml
- filename: imgur-tags-api-openapi.yml
  format: yaml
  label: Imgur Tags API
  slug: imgur-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-tags-api-openapi.yml
- filename: imgur-topic-api-openapi.yml
  format: yaml
  label: Imgur Topic API
  slug: imgur-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-topic-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Imgur Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Imgur secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Imgur
provider_slug: imgur
scheme_count: 2
schemes:
- description: 'Anonymous access. Header value: `Client-ID <CLIENT_ID>`.'
  in: header
  name: ClientId
  parameter: Authorization
  sources:
  - openapi/imgur-account-api-openapi.yml
  - openapi/imgur-album-api-openapi.yml
  - openapi/imgur-auth-api-openapi.yml
  - openapi/imgur-comment-api-openapi.yml
  - openapi/imgur-gallery-api-openapi.yml
  - openapi/imgur-image-api-openapi.yml
  - openapi/imgur-memegen-api-openapi.yml
  - openapi/imgur-notification-api-openapi.yml
  - openapi/imgur-tags-api-openapi.yml
  - openapi/imgur-topic-api-openapi.yml
  type: apiKey
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  sources:
  - openapi/imgur-account-api-openapi.yml
  - openapi/imgur-album-api-openapi.yml
  - openapi/imgur-auth-api-openapi.yml
  - openapi/imgur-comment-api-openapi.yml
  - openapi/imgur-gallery-api-openapi.yml
  - openapi/imgur-image-api-openapi.yml
  - openapi/imgur-memegen-api-openapi.yml
  - openapi/imgur-notification-api-openapi.yml
  - openapi/imgur-tags-api-openapi.yml
  - openapi/imgur-topic-api-openapi.yml
  type: oauth2
slug: imgur-authentication
source_filename: imgur-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/imgur-account-api-openapi.yml, openapi/imgur-album-api-openapi.yml, openapi/imgur-auth-api-openapi.yml,\n  openapi/imgur-comment-api-openapi.yml, openapi/imgur-gallery-api-openapi.yml, openapi/imgur-image-api-openapi.yml,\n  openapi/imgur-memegen-api-openapi.yml, openapi/imgur-notification-api-openapi.yml, openapi/imgur-tags-api-openapi.yml,\n  openapi/imgur-topic-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ClientId\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Anonymous access. Header value: `Client-ID <CLIENT_ID>`.'\n  sources:\n  - openapi/imgur-account-api-openapi.yml\n  - openapi/imgur-album-api-openapi.yml\n  - openapi/imgur-auth-api-openapi.yml\n  - openapi/imgur-comment-api-openapi.yml\n  - openapi/imgur-gallery-api-openapi.yml\n  - openapi/imgur-image-api-openapi.yml\n  - openapi/imgur-memegen-api-openapi.yml\n\
  \  - openapi/imgur-notification-api-openapi.yml\n  - openapi/imgur-tags-api-openapi.yml\n  - openapi/imgur-topic-api-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n    scopes: 0\n  description: Per-user OAuth2 authorization.\n  sources:\n  - openapi/imgur-account-api-openapi.yml\n  - openapi/imgur-album-api-openapi.yml\n  - openapi/imgur-auth-api-openapi.yml\n  - openapi/imgur-comment-api-openapi.yml\n  - openapi/imgur-gallery-api-openapi.yml\n  - openapi/imgur-image-api-openapi.yml\n  - openapi/imgur-memegen-api-openapi.yml\n  - openapi/imgur-notification-api-openapi.yml\n  - openapi/imgur-tags-api-openapi.yml\n  - openapi/imgur-topic-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/imgur/authentication/imgur-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Photography
- Image
- Image Hosting
- Albums
- Gallery
- Social
- Memes
- Content Sharing
- Public APIs
---
