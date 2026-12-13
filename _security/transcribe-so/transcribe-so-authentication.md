---
anonymous_access: false
api_key_in: []
api_specs:
- filename: transcribe-so-account-api-openapi.yml
  format: yaml
  label: Transcribe.so Account API
  slug: transcribe-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-account-api-openapi.yml
- filename: transcribe-so-clips-api-openapi.yml
  format: yaml
  label: Transcribe.so Clips API
  slug: transcribe-so-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-clips-api-openapi.yml
- filename: transcribe-so-pipelines-api-openapi.yml
  format: yaml
  label: Transcribe.so Pipelines API
  slug: transcribe-so-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-pipelines-api-openapi.yml
- filename: transcribe-so-quotes-api-openapi.yml
  format: yaml
  label: Transcribe.so Quotes API
  slug: transcribe-so-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-quotes-api-openapi.yml
- filename: transcribe-so-realtime-api-openapi.yml
  format: yaml
  label: Transcribe.so Realtime API
  slug: transcribe-so-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-realtime-api-openapi.yml
- filename: transcribe-so-transcriptions-api-openapi.yml
  format: yaml
  label: Transcribe.so Transcriptions API
  slug: transcribe-so-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-transcriptions-api-openapi.yml
- filename: transcribe-so-translations-api-openapi.yml
  format: yaml
  label: Transcribe.so Translations API
  slug: transcribe-so-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-translations-api-openapi.yml
- filename: transcribe-so-uploads-api-openapi.yml
  format: yaml
  label: Transcribe.so Uploads API
  slug: transcribe-so-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-uploads-api-openapi.yml
- filename: transcribe-so-webhooks-api-openapi.yml
  format: yaml
  label: Transcribe.so Webhooks API
  slug: transcribe-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Transcribe.so Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Transcribe.so secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Transcribe.so
provider_slug: transcribe-so
scheme_count: 2
schemes:
- bearerFormat: tsk_live_<secret>
  description: 'Get a key at https://transcribe.so/settings/api-keys. Pass it as

    `Authorization: Bearer tsk_live_<secret>` on every request. Keys

    carry `scopes`: `["read","write"]` (full access, default) or

    `["read"]` (read-only: GET endpoints only; any POST/DELETE returns

    403 `scope_forbidden`, including quotes and uploads). A key may

    also carry an optional monthly spend cap: once transcription jobs,

    clip render'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/transcribe-so-openapi.yml
  type: http
- description: 'Per-user OAuth 2.1 (authorization code + PKCE S256) for agent

    clients (ChatGPT, Claude). The resulting access token is a JWT

    sent as `Authorization: Bearer <jwt>` on every request. Server

    metadata: https://transcribe.so/.well-known/oauth-authorization-server

    (dynamic client registration supported). Webhook endpoints reject

    OAuth tokens with 403. OAuth tokens are always full access; for a

    read-only'
  flows:
  - authorizationUrl: https://transcribe.so/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://transcribe.so/oauth/token
  name: OAuth2
  sources:
  - openapi/transcribe-so-openapi.yml
  type: oauth2
slug: transcribe-so-authentication
source_filename: transcribe-so-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/transcribe-so-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: tsk_live_<secret>\n  description: |-\n    Get a key at https://transcribe.so/settings/api-keys. Pass it as\n    `Authorization: Bearer tsk_live_<secret>` on every request. Keys\n    carry `scopes`: `[\"read\",\"write\"]` (full access, default) or\n    `[\"read\"]` (read-only: GET endpoints only; any POST/DELETE returns\n    403 `scope_forbidden`, including quotes and uploads). A key may\n    also carry an optional monthly spend cap: once transcription jobs,\n    clip render\n  sources:\n  - openapi/transcribe-so-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://transcribe.so/oauth/authorize\n    tokenUrl: https://transcribe.so/oauth/token\n    scopes: 2\n  description: |-\n\
  \    Per-user OAuth 2.1 (authorization code + PKCE S256) for agent\n    clients (ChatGPT, Claude). The resulting access token is a JWT\n    sent as `Authorization: Bearer <jwt>` on every request. Server\n    metadata: https://transcribe.so/.well-known/oauth-authorization-server\n    (dynamic client registration supported). Webhook endpoints reject\n    OAuth tokens with 403. OAuth tokens are always full access; for a\n    read-only\n  sources:\n  - openapi/transcribe-so-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/transcribe-so/authentication/transcribe-so-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Speech-to-Text
- Artificial Intelligence
- Transcription
- Developer Tools
---
