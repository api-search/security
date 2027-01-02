---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: startpinch-com-audio-video-separation-api-openapi.yml
  format: yaml
  label: Pinch Audio & Video Separation API
  slug: startpinch-com-audio-video-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-audio-video-separation-api-openapi.yml
- filename: startpinch-com-karaoke-video-maker-api-openapi.yml
  format: yaml
  label: Pinch Karaoke Video Maker API
  slug: startpinch-com-karaoke-video-maker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-karaoke-video-maker-api-openapi.yml
- filename: startpinch-com-real-time-translation-api-openapi.yml
  format: yaml
  label: Pinch Real-time Translation API
  slug: startpinch-com-real-time-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-real-time-translation-api-openapi.yml
- filename: startpinch-com-silence-filler-remover-api-openapi.yml
  format: yaml
  label: Pinch Silence & Filler Remover API
  slug: startpinch-com-silence-filler-remover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-silence-filler-remover-api-openapi.yml
- filename: startpinch-com-video-dubbing-api-openapi.yml
  format: yaml
  label: Pinch Video Dubbing API
  slug: startpinch-com-video-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-video-dubbing-api-openapi.yml
- filename: startpinch-com-video-subtitles-api-openapi.yml
  format: yaml
  label: Pinch Video Subtitles API
  slug: startpinch-com-video-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-video-subtitles-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Pinch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pinch secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pinch
provider_slug: startpinch-com
scheme_count: 4
schemes:
- description: API key from the Pinch Developer Portal (https://portal.startpinch.com/dashboard/developers) for Video Dubbing and Real-time Translation.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/startpinch-com-openapi.yml
  type: http
- description: Optional signed pass token from a $3.99 24-Hour Pass or $9/mo Audio Pro subscription (unlocks 1 GB uploads, >60s full subtitles, captioned MP4 burn-in, full silence exports, and full karaoke MP4s).
  in: header
  name: pinchPass
  parameter: X-Pinch-Pass
  sources:
  - openapi/startpinch-com-openapi.yml
  type: apiKey
- description: Optional signed pass token for Audio & Video Separation Pro limits (1 GB uploads, clean MP4 remux, and lossless WAV stems).
  in: header
  name: pinchSepPass
  parameter: X-Pinch-Sep-Pass
  sources:
  - openapi/startpinch-com-openapi.yml
  type: apiKey
- description: 'OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration, used by the remote MCP connector ("Sign in with Pinch"). Public clients (token_endpoint_auth_methods_supported: none).'
  flows:
    authorizationCode:
      authorizationUrl: https://api.startpinch.com/authorize
      scopes:
      - dubbing
      - apikeys:write
      - live-translation
      tokenUrl: https://api.startpinch.com/api/oauth/token
  name: mcpOAuth
  registration_endpoint: https://api.startpinch.com/api/oauth/register
  sources:
  - https://api.startpinch.com/.well-known/oauth-authorization-server
  - https://startpinch.com/docs/mcp
  type: oauth2
slug: startpinch-com-authentication
source_filename: startpinch-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://startpinch.com/docs/dubbing-api#authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key from the Pinch Developer Portal (https://portal.startpinch.com/dashboard/developers) for Video Dubbing and Real-time Translation.\n  sources:\n  - openapi/startpinch-com-openapi.yml\n- name: pinchPass\n  type: apiKey\n  in: header\n  parameter: X-Pinch-Pass\n  description: Optional signed pass token from a $3.99 24-Hour Pass or $9/mo Audio Pro subscription (unlocks 1 GB uploads, >60s full subtitles, captioned MP4 burn-in, full silence exports, and full karaoke MP4s).\n  sources:\n  - openapi/startpinch-com-openapi.yml\n- name: pinchSepPass\n  type: apiKey\n  in: header\n  parameter: X-Pinch-Sep-Pass\n  description: Optional signed pass token for Audio & Video Separation Pro limits (1 GB uploads, clean MP4\
  \ remux, and lossless WAV stems).\n  sources:\n  - openapi/startpinch-com-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  description: 'OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration, used by the remote MCP connector (\"Sign in with Pinch\"). Public clients (token_endpoint_auth_methods_supported: none).'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.startpinch.com/authorize\n      tokenUrl: https://api.startpinch.com/api/oauth/token\n      scopes:\n      - dubbing\n      - apikeys:write\n      - live-translation\n  registration_endpoint: https://api.startpinch.com/api/oauth/register\n  sources:\n  - https://api.startpinch.com/.well-known/oauth-authorization-server\n  - https://startpinch.com/docs/mcp\ndocs: https://startpinch.com/docs/dubbing-api#authentication\nnotes:\n- 'All Dubbing/Live Translation REST requests use \"Authorization: Bearer <your-api-token>\" (docs).'\n- Live translation ws_url carries a pre-signed token valid\
  \ for 60 seconds.\n- Free browser media tools need no signup; X-Pinch-Pass / X-Pinch-Sep-Pass headers unlock paid limits.\nrelated_docs:\n- https://startpinch.com/docs/mcp\n- https://startpinch.com/docs/troubleshooting\n"
source_yaml_url: https://artifacts.apis.io/startpinch-com/authentication/startpinch-com-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Speech Translation
- Video Dubbing
- Real-Time Translation
- Voice AI
- Audio Processing
- Subtitles
- MCP
---
