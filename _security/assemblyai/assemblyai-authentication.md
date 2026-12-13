---
anonymous_access: false
api_key_in: []
api_specs:
- filename: assemblyai-transcript-api-openapi.yml
  format: yaml
  label: AssemblyAI Transcript API
  slug: assemblyai-transcript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assemblyai/openapi/assemblyai-transcript-api-openapi.yml
auth_types: []
description: AssemblyAI uses temporary tokens for authentication. The token can be sent in the Authorization header (raw or as a Bearer token) or as a `token` query‑parameter on WebSocket URLs.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AssemblyAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: AssemblyAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AssemblyAI
provider_slug: assemblyai
scheme_count: 2
schemes:
- evidence: The client fetches the token from your server, then passes it in place of the API key. On the WebSocket API a browser sends it in the token query parameter, and a client that can set headers may send it in the Authorization header instead, raw or after Bearer.
  header: Authorization
  how_to_obtain: Mint a temporary token by POSTing to https://token.us.assemblyai.com/v1/token (or the appropriate zone) with your API key in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
- evidence: Browsers cannot set headers on a WebSocket handshake, which is why the API also accepts the credential as a token query parameter.
  how_to_obtain: Mint a temporary token by POSTing to https://token.us.assemblyai.com/v1/token (or the appropriate zone) with your API key in the Authorization header.
  location: query
  name: token query parameter
  type: other
slug: assemblyai-authentication
source_filename: assemblyai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.assemblyai.com/docs/tts/authenticate-with-a-temporary-token
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.assemblyai.com/docs/tts/authenticate-with-a-temporary-token\nsources:\n- https://www.assemblyai.com/docs/tts/authenticate-with-a-temporary-token\n- https://www.assemblyai.com/docs/temporary-tokens\n- https://www.assemblyai.com/docs/streaming/api-spec/generate-streaming-token\n- https://www.assemblyai.com/docs/streaming/authenticate-with-a-temporary-token\ndescription: AssemblyAI uses temporary tokens for authentication. The token can be sent in the Authorization header (raw or as a Bearer token)\n  or as a `token` query‑parameter on WebSocket URLs.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: The client fetches the token from your server, then passes it in place of the API key. On the WebSocket API a browser sends it in\n    the token query parameter, and a client that can set headers may send it in the Authorization header instead, raw or after\
  \ Bearer.\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a temporary token by POSTing to https://token.us.assemblyai.com/v1/token (or the appropriate zone) with your API key in\n    the Authorization header.\n- type: other\n  name: token query parameter\n  evidence: Browsers cannot set headers on a WebSocket handshake, which is why the API also accepts the credential as a token query parameter.\n  location: query\n  how_to_obtain: Mint a temporary token by POSTing to https://token.us.assemblyai.com/v1/token (or the appropriate zone) with your API key in\n    the Authorization header.\nnote: No OAuth2 flows are documented for AssemblyAI; authentication is performed via temporary tokens as described above.\ndocs: https://www.assemblyai.com/docs/tts/authenticate-with-a-temporary-token\n"
source_yaml_url: https://artifacts.apis.io/assemblyai/authentication/assemblyai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Audio
- Speech
- Transcription
- Speech-to-Text
- Voice
- Real-Time
- Voice AI
---
