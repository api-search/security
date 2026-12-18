---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elbic-formerly-kugelaudio-browser-tokens-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Browser tokens API
  slug: elbic-formerly-kugelaudio-browser-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-browser-tokens-api-openapi.yml
- filename: elbic-formerly-kugelaudio-dictionaries-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Dictionaries API
  slug: elbic-formerly-kugelaudio-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-dictionaries-api-openapi.yml
- filename: elbic-formerly-kugelaudio-elevenlabs-compatible-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) ElevenLabs compatible API
  slug: elbic-formerly-kugelaudio-elevenlabs-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-elevenlabs-compatible-api-openapi.yml
- filename: elbic-formerly-kugelaudio-models-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Models API
  slug: elbic-formerly-kugelaudio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-models-api-openapi.yml
- filename: elbic-formerly-kugelaudio-projects-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Projects API
  slug: elbic-formerly-kugelaudio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-projects-api-openapi.yml
- filename: elbic-formerly-kugelaudio-text-to-speech-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Text to Speech API
  slug: elbic-formerly-kugelaudio-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-text-to-speech-api-openapi.yml
- filename: elbic-formerly-kugelaudio-voices-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Voices API
  slug: elbic-formerly-kugelaudio-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-voices-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: elbic (formerly KugelAudio) Authentication
name_suffix: Authentication
oauth_flows: []
overview: elbic (formerly KugelAudio) declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: elbic (formerly KugelAudio)
provider_slug: elbic-formerly-kugelaudio
scheme_count: 5
schemes:
- description: 'API key as Authorization: Bearer YOUR_API_KEY (HTTP and WebSocket handshake).'
  name: BearerAuth
  scheme: bearer
  type: http
- description: Equivalent X-API-Key header on the native API.
  header: X-API-Key
  in: header
  name: ApiKeyHeader
  type: apiKey
- description: KugelAudio API key in the ElevenLabs xi-api-key header on the /11labs compatible routes.
  header: xi-api-key
  in: header
  name: ElevenLabsApiKey
  type: apiKey
- deprecated: true
  description: '"The `api_key` query parameter is deprecated for HTTP and WebSocket requests. It remains available for legacy clients."'
  in: query
  name: api_key query parameter
  param: api_key
  type: apiKey
- description: Short-lived browser tokens issued from a server-side key (POST /v1/auth/browser-token), so keys stay out of client code.
  docs: https://docs.elbic.com/api-reference/endpoints/browser-tokens
  name: Browser token
  operation: issue_browser_token_v1_auth_browser_token_post
  scheme: bearer
  type: http
slug: elbic-formerly-kugelaudio-authentication
source_filename: elbic-formerly-kugelaudio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.elbic.com/api-reference/authentication\ndocs: https://docs.elbic.com/api-reference/authentication\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key as Authorization: Bearer YOUR_API_KEY (HTTP and WebSocket handshake).'\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: Equivalent X-API-Key header on the native API.\n- name: ElevenLabsApiKey\n  type: apiKey\n  in: header\n  header: xi-api-key\n  description: KugelAudio API key in the ElevenLabs xi-api-key header on the /11labs compatible routes.\n- name: api_key query parameter\n  type: apiKey\n  in: query\n  param: api_key\n  deprecated: true\n  description: '\"The `api_key` query parameter is deprecated for HTTP and WebSocket requests. It remains available\n    for legacy clients.\"'\n- name: Browser token\n  type: http\n  scheme: bearer\n  operation: issue_browser_token_v1_auth_browser_token_post\n\
  \  description: Short-lived browser tokens issued from a server-side key (POST /v1/auth/browser-token), so keys stay\n    out of client code.\n  docs: https://docs.elbic.com/api-reference/endpoints/browser-tokens\nkey_management:\n  scope: Dashboard API keys are scoped to a project.\n  permissions:\n  - All\n  - Read only\n  - Restricted (per resource None / Read / Write or Allowed)\n  expiry: Chosen at creation, editable later\n  revocation: A revoked key cannot be restored.\n  env_var: KUGELAUDIO_API_KEY\n  propagation: permission change can take roughly 30 seconds, and in rare cases a few minutes\nregions:\n  docs: https://docs.elbic.com/guides/regions\n  note: EU endpoint api.eu.elbic.com; send the key without the eu- prefix on raw requests (only the SDKs strip it).\n"
source_yaml_url: https://artifacts.apis.io/elbic-formerly-kugelaudio/authentication/elbic-formerly-kugelaudio-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Voice AI
- Text to Speech
- Speech Recognition
- Speech to Speech
- Audio
- Artificial Intelligence
- Voice Agents
---
