---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dotwave-ai-live-api-openapi.yml
  format: yaml
  label: .wave Live API
  slug: dotwave-ai-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-live-api-openapi.yml
- filename: dotwave-ai-models-api-openapi.yml
  format: yaml
  label: .wave Models API
  slug: dotwave-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-models-api-openapi.yml
- filename: dotwave-ai-operations-api-openapi.yml
  format: yaml
  label: .wave Operations API
  slug: dotwave-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-operations-api-openapi.yml
- filename: dotwave-ai-projects-api-openapi.yml
  format: yaml
  label: .wave Projects API
  slug: dotwave-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-projects-api-openapi.yml
- filename: dotwave-ai-sessions-api-openapi.yml
  format: yaml
  label: .wave Sessions API
  slug: dotwave-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-sessions-api-openapi.yml
- filename: dotwave-ai-transcription-api-openapi.yml
  format: yaml
  label: .wave Transcription API
  slug: dotwave-ai-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-transcription-api-openapi.yml
- filename: dotwave-ai-usage-api-openapi.yml
  format: yaml
  label: .wave Usage API
  slug: dotwave-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-usage-api-openapi.yml
- filename: dotwave-ai-chat-completions-api-openapi.yml
  format: yaml
  label: .wave Chat Completions API
  slug: dotwave-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-chat-completions-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: .wave Authentication
name_suffix: Authentication
oauth_flows: []
overview: .wave declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: .wave
provider_slug: dotwave-ai
scheme_count: 4
schemes:
- applies_to:
  - REST
  - Live API WebSocket
  - Realtime API WebSocket
  description: Signup issues an API key, `wk_…`, shown once. Create more keys, and revoke them, in the console. The key authenticates every REST call and every WebSocket.
  format: 'Authorization: Bearer <API key>'
  header: Authorization
  in: header
  key_prefix: wk_
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to:
  - REST
  description: REST calls also accept the key in an `X-API-Key` header.
  header: X-API-Key
  in: header
  name: apiKeyHeader
  type: apiKey
- applies_to:
  - Deepgram-compatible API WebSocket
  format: 'Authorization: Token <API key>'
  header: Authorization
  in: header
  name: deepgramToken
  type: apiKey
- description: A client secret opens one session. Create it on your server with your API key (POST /v1/live/client_secrets or POST /v1/realtime/client_secrets) and hand only its value to the browser. It expires after `expires_after.seconds`, 60 by default, 600 at most. A client that can set headers may send it in the Authorization header instead. An API key is never accepted in the query string.
  docs:
  - https://dotwave.ai/docs/live/client-secrets/
  - https://dotwave.ai/docs/realtime/client-secrets/
  in: query
  issued_by:
  - client_secrets_v1_live_client_secrets_post
  - realtime_client_secrets_v1_realtime_client_secrets_post
  name: clientSecret
  parameter: token
  type: apiKey
slug: dotwave-ai-authentication
source_filename: dotwave-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://dotwave.ai/docs/authentication/index.md\ndocs: https://dotwave.ai/docs/authentication/\nnote: The OpenAPI declares no securitySchemes; it models auth as `authorization` and `x-api-key` header parameters on each operation. The scheme profile below is read from the authentication docs.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <API key>'\n  key_prefix: wk_\n  description: Signup issues an API key, `wk_…`, shown once. Create more keys, and revoke them, in the console. The key authenticates every REST call and every WebSocket.\n  applies_to: [REST, Live API WebSocket, Realtime API WebSocket]\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: REST calls also accept the key in an `X-API-Key` header.\n  applies_to: [REST]\n- name: deepgramToken\n  type: apiKey\n  in: header\n  header: Authorization\n\
  \  format: 'Authorization: Token <API key>'\n  applies_to: [Deepgram-compatible API WebSocket]\n- name: clientSecret\n  type: apiKey\n  in: query\n  parameter: token\n  description: A client secret opens one session. Create it on your server with your API key (POST /v1/live/client_secrets or POST /v1/realtime/client_secrets) and hand only its value to the browser. It expires after `expires_after.seconds`, 60 by default, 600 at most. A client that can set headers may send it in the Authorization header instead. An API key is never accepted in the query string.\n  issued_by: [client_secrets_v1_live_client_secrets_post, realtime_client_secrets_v1_realtime_client_secrets_post]\n  docs: [https://dotwave.ai/docs/live/client-secrets/, https://dotwave.ai/docs/realtime/client-secrets/]\nkey_management:\n  console: https://api.dotwave.ai/dashboard/api-keys\n  revocation: Revoke a key in the console; requests with it then fail with `key_revoked`.\n  oauth: false\n"
source_yaml_url: https://artifacts.apis.io/dotwave-ai/authentication/dotwave-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- Speech Recognition
- Speech to Speech
- Transcription
- Voice AI
- Real-Time
- WebSocket
---
