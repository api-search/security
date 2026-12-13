---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aircaps-ai-account-api-openapi.yml
  format: yaml
  label: AirCaps AI Account API
  slug: aircaps-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-account-api-openapi.yml
- filename: aircaps-ai-diarizations-api-openapi.yml
  format: yaml
  label: AirCaps AI Diarizations API
  slug: aircaps-ai-diarizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-diarizations-api-openapi.yml
- filename: aircaps-ai-files-api-openapi.yml
  format: yaml
  label: AirCaps AI Files API
  slug: aircaps-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-files-api-openapi.yml
- filename: aircaps-ai-realtime-api-openapi.yml
  format: yaml
  label: AirCaps AI Realtime API
  slug: aircaps-ai-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-realtime-api-openapi.yml
- filename: aircaps-ai-speakers-api-openapi.yml
  format: yaml
  label: AirCaps AI Speakers API
  slug: aircaps-ai-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-speakers-api-openapi.yml
- filename: aircaps-ai-transcripts-api-openapi.yml
  format: yaml
  label: AirCaps AI Transcripts API
  slug: aircaps-ai-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircaps-ai/openapi/aircaps-ai-transcripts-api-openapi.yml
auth_types: []
description: Authentication methods as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AirCaps AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: AirCaps AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AirCaps AI
provider_slug: aircaps-ai
scheme_count: 2
schemes:
- evidence: "REST requests and server-side WebSocket connections use an API key in the Authorization header: \n Authorization : Bearer aircaps_sk_..."
  header: Authorization
  how_to_obtain: 'Create keys in the console: console.aircaps.ai → API keys'
  location: header
  name: API Key
  type: http-bearer
- evidence: Pass it as ?token=aircaps_rt_... on the WebSocket URL instead of exposing your API key.
  how_to_obtain: Create a short‑lived token on your backend with POST /v1/realtime/token using an API key
  location: query
  name: Client‑side streaming token
  type: apiKey
slug: aircaps-ai-authentication
source_filename: aircaps-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://aircaps.ai/docs/authentication
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aircaps.ai/docs/authentication\nsources:\n- https://aircaps.ai/docs/authentication\n- https://aircaps.ai/docs/api-reference/realtime-token\n- https://aircaps.ai/docs/guides/client-side-streaming\n- https://aircaps.ai/docs/quickstart\ndescription: Authentication methods as documented\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: \"REST requests and server-side WebSocket connections use an API key in the Authorization header: \\n Authorization : Bearer aircaps_sk_...\"\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create keys in the console: console.aircaps.ai → API keys'\n- type: apiKey\n  name: Client‑side streaming token\n  evidence: Pass it as ?token=aircaps_rt_... on the WebSocket URL instead of exposing your API key.\n  location: query\n  how_to_obtain: Create a short‑lived token on your backend with POST /v1/realtime/token using an API\
  \ key\nnote: No OAuth2 flows are documented.\ndocs: https://aircaps.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/aircaps-ai/authentication/aircaps-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Voice AI
- Speech-to-Text
- Diarization
- Speaker Identification
---
