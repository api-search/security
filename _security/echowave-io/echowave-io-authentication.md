---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: echowave-io-account-api-openapi.yml
  format: yaml
  label: EchoWave Account API
  slug: echowave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-account-api-openapi.yml
- filename: echowave-io-clips-api-openapi.yml
  format: yaml
  label: EchoWave Clips API
  slug: echowave-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-clips-api-openapi.yml
- filename: echowave-io-media-api-openapi.yml
  format: yaml
  label: EchoWave Media API
  slug: echowave-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-media-api-openapi.yml
- filename: echowave-io-projects-api-openapi.yml
  format: yaml
  label: EchoWave Projects API
  slug: echowave-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-projects-api-openapi.yml
- filename: echowave-io-renders-api-openapi.yml
  format: yaml
  label: EchoWave Renders API
  slug: echowave-io-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-renders-api-openapi.yml
- filename: echowave-io-segments-api-openapi.yml
  format: yaml
  label: EchoWave Segments API
  slug: echowave-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-segments-api-openapi.yml
- filename: echowave-io-status-api-openapi.yml
  format: yaml
  label: EchoWave Status API
  slug: echowave-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-status-api-openapi.yml
- filename: echowave-io-stock-api-openapi.yml
  format: yaml
  label: EchoWave Stock API
  slug: echowave-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-stock-api-openapi.yml
- filename: echowave-io-subtitles-api-openapi.yml
  format: yaml
  label: EchoWave Subtitles API
  slug: echowave-io-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-subtitles-api-openapi.yml
- filename: echowave-io-templates-api-openapi.yml
  format: yaml
  label: EchoWave Templates API
  slug: echowave-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-templates-api-openapi.yml
- filename: echowave-io-tools-api-openapi.yml
  format: yaml
  label: EchoWave Tools API
  slug: echowave-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-tools-api-openapi.yml
- filename: echowave-io-voices-api-openapi.yml
  format: yaml
  label: EchoWave Voices API
  slug: echowave-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-voices-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: EchoWave Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: EchoWave secures its APIs with apiKey, http, oauth2, and openIdConnect across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: EchoWave
provider_slug: echowave-io
scheme_count: 4
schemes:
- description: API key from EchoWave account settings (/app/settings).
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/echowave-io-openapi.yml
  type: apiKey
- description: OAuth JWT access token, a Firebase ID token, or an API key as a bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/echowave-io-openapi.yml
  type: http
- flows:
  - authorizationUrl: https://echowave.io/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://echowave.io/api/auth/oauth2/token
  name: OAuth2
  sources:
  - openapi/echowave-io-openapi.yml
  type: oauth2
- name: OpenIDConnect
  openIdConnectUrl: https://echowave.io/.well-known/openid-configuration
  sources:
  - openapi/echowave-io-openapi.yml
  type: openIdConnect
slug: echowave-io-authentication
source_filename: echowave-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/echowave-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  - openIdConnect\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key from EchoWave account settings (/app/settings).\n  sources:\n  - openapi/echowave-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: OAuth JWT access token, a Firebase ID token, or an API key as a bearer token.\n  sources:\n  - openapi/echowave-io-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://echowave.io/api/auth/oauth2/authorize\n    tokenUrl: https://echowave.io/api/auth/oauth2/token\n    scopes: 2\n  sources:\n  - openapi/echowave-io-openapi.yml\n- name: OpenIDConnect\n  type: openIdConnect\n  openIdConnectUrl: https://echowave.io/.well-known/openid-configuration\n\
  \  sources:\n  - openapi/echowave-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/echowave-io/authentication/echowave-io-authentication.yml
summary_line: apiKey/http/oauth2/openIdConnect · 4 schemes
tags:
- Company
- Video Editing
- Video Rendering
- Audio
- Subtitles
- Text-to-Speech
- MCP
- AI Video
---
