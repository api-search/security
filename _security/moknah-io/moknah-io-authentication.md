---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: moknah-io-mobile-api-openapi.yml
  format: yaml
  label: Moknah Mobile API
  slug: moknah-io-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-mobile-api-openapi.yml
- filename: moknah-io-notifications-api-openapi.yml
  format: yaml
  label: Moknah Notifications API
  slug: moknah-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-notifications-api-openapi.yml
- filename: moknah-io-process-text-api-openapi.yml
  format: yaml
  label: Moknah Process Text API
  slug: moknah-io-process-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-process-text-api-openapi.yml
- filename: moknah-io-stt-api-openapi.yml
  format: yaml
  label: Moknah STT API
  slug: moknah-io-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-stt-api-openapi.yml
- filename: moknah-io-tts-api-openapi.yml
  format: yaml
  label: Moknah TTS API
  slug: moknah-io-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-tts-api-openapi.yml
- filename: moknah-io-voices-api-openapi.yml
  format: yaml
  label: Moknah Voices API
  slug: moknah-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-voices-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Moknah Authentication
name_suffix: Authentication
oauth_flows: []
overview: Moknah secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Moknah
provider_slug: moknah-io
scheme_count: 4
schemes:
- description: Web session cookie used by the notifications endpoints (dashboard surface).
  in: cookie
  name: cookieAuth
  parameter: sessionid
  sources:
  - openapi/moknah-io-openapi.yml
  type: apiKey
- description: 'REST API key sent as Authorization: Bearer YOUR_API_KEY; keys start with mk_. WebSocket endpoints also accept ?api_key=.'
  key_prefix: mk_
  key_settings:
  - allowed services (tts, tts_ws, stt, stt_ws)
  - voice type
  - credit limit
  - requests per minute
  - credits per minute
  - IP allowlist
  - expiry
  name: tokenAuth
  scheme: bearer
  sources:
  - openapi/moknah-io-openapi.yml
  type: http
- applies_to: https://moknah.io/mcp
  authorization_url: https://moknah.io/oauth/authorize
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  name: mcpOAuth
  registration_url: https://moknah.io/oauth/register
  sources:
  - https://moknah.io/docs/md/mcp/overview.md
  - https://moknah.io/.well-known/oauth-authorization-server
  token_url: https://moknah.io/oauth/token
  type: oauth2
- applies_to: https://api.moknah.io/process-text
  description: Company API key (not a dashboard API key).
  in: header
  name: articleToSpeechCompanyKey
  parameter: Authorization
  sources:
  - https://moknah.io/docs/md/api/article-to-speech.md
  type: apiKey
slug: moknah-io-authentication
source_filename: moknah-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://moknah.io/docs/md/api/overview.md\n- https://moknah.io/docs/md/mcp/overview.md\n- https://moknah.io/docs/md/security/index.md\n- openapi/moknah-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: sessionid\n  sources:\n  - openapi/moknah-io-openapi.yml\n  description: Web session cookie used by the notifications endpoints (dashboard surface).\n- name: tokenAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/moknah-io-openapi.yml\n  description: 'REST API key sent as Authorization: Bearer YOUR_API_KEY; keys start with mk_. WebSocket endpoints also accept ?api_key=.'\n  key_prefix: mk_\n  key_settings:\n  - allowed services (tts, tts_ws, stt, stt_ws)\n  - voice type\n  - credit limit\n  - requests per minute\n  - credits per minute\n  - IP allowlist\n  - expiry\n- name: mcpOAuth\n  type: oauth2\n  flows:\n\
  \  - authorization_code (PKCE S256)\n  - refresh_token\n  authorization_url: https://moknah.io/oauth/authorize\n  token_url: https://moknah.io/oauth/token\n  registration_url: https://moknah.io/oauth/register\n  applies_to: https://moknah.io/mcp\n  sources:\n  - https://moknah.io/docs/md/mcp/overview.md\n  - https://moknah.io/.well-known/oauth-authorization-server\n- name: articleToSpeechCompanyKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  applies_to: https://api.moknah.io/process-text\n  description: Company API key (not a dashboard API key).\n  sources:\n  - https://moknah.io/docs/md/api/article-to-speech.md\ndocs: https://moknah.io/docs/md/api/overview.md\n"
source_yaml_url: https://artifacts.apis.io/moknah-io/authentication/moknah-io-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Text-to-Speech
- Speech-to-Text
- Voice AI
- Arabic
- Audiobooks
- MCP
- Voice Cloning
---
