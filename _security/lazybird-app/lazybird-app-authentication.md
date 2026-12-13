---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: lazybird-app-auth-api-openapi.yml
  format: yaml
  label: Lazybird Auth API
  slug: lazybird-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-auth-api-openapi.yml
- filename: lazybird-app-checkout-api-openapi.yml
  format: yaml
  label: Lazybird Checkout API
  slug: lazybird-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-checkout-api-openapi.yml
- filename: lazybird-app-generate-speech-api-openapi.yml
  format: yaml
  label: Lazybird Generate Speech API
  slug: lazybird-app-generate-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-generate-speech-api-openapi.yml
- filename: lazybird-app-me-api-openapi.yml
  format: yaml
  label: Lazybird Me API
  slug: lazybird-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-me-api-openapi.yml
- filename: lazybird-app-music-api-openapi.yml
  format: yaml
  label: Lazybird Music API
  slug: lazybird-app-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-music-api-openapi.yml
- filename: lazybird-app-projects-api-openapi.yml
  format: yaml
  label: Lazybird Projects API
  slug: lazybird-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-projects-api-openapi.yml
- filename: lazybird-app-status-api-openapi.yml
  format: yaml
  label: Lazybird Status API
  slug: lazybird-app-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-status-api-openapi.yml
- filename: lazybird-app-stock-api-openapi.yml
  format: yaml
  label: Lazybird Stock API
  slug: lazybird-app-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-stock-api-openapi.yml
- filename: lazybird-app-voices-api-openapi.yml
  format: yaml
  label: Lazybird Voices API
  slug: lazybird-app-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-voices-api-openapi.yml
- filename: lazybird-app-jobs-api-openapi.yml
  format: yaml
  label: Lazybird Jobs API
  slug: lazybird-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-jobs-api-openapi.yml
- filename: lazybird-app-avatars-api-openapi.yml
  format: yaml
  label: Lazybird Avatars API
  slug: lazybird-app-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-avatars-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Lazybird Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lazybird secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Lazybird
provider_slug: lazybird-app
scheme_count: 3
schemes:
- in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/lazybird-app-openapi.json
  type: apiKey
- in: query
  name: apiKeyQuery
  parameter: api_key
  sources:
  - openapi/lazybird-app-openapi.json
  type: apiKey
- authorization_server: https://api.lazybird.app
  name: mcpOAuth
  scopes:
  - lazybird
  source: https://api.lazybird.app/.well-known/oauth-protected-resource/mcp
  surface: https://api.lazybird.app/mcp
  type: oauth2
slug: lazybird-app-authentication
source_filename: lazybird-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: searched\nsource: https://www.lazybird.app/docs/api-reference\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/lazybird-app-openapi.json\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  sources:\n  - openapi/lazybird-app-openapi.json\n- name: mcpOAuth\n  type: oauth2\n  surface: https://api.lazybird.app/mcp\n  authorization_server: https://api.lazybird.app\n  scopes:\n  - lazybird\n  source: https://api.lazybird.app/.well-known/oauth-protected-resource/mcp\ndocs: https://www.lazybird.app/docs/api-reference#authentication\nkey_by_email: 'Agents can get a key without the UI: requestLoginCode then verifyLoginCode (codes expire after 10 minutes and work once).'\n"
source_yaml_url: https://artifacts.apis.io/lazybird-app/authentication/lazybird-app-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Artificial Intelligence
- Voiceover
- Text-to-Speech
- Creator Tools
- Multilingual
- MCP
- Voice Cloning
---
