---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pollinations-ai-account-api-openapi.yml
  format: yaml
  label: Pollinations.ai Account API
  slug: pollinations-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-account-api-openapi.yml
- filename: pollinations-ai-audio-api-openapi.yml
  format: yaml
  label: Pollinations.ai Audio API
  slug: pollinations-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-audio-api-openapi.yml
- filename: pollinations-ai-community-agents-api-openapi.yml
  format: yaml
  label: Pollinations.ai Community Agents API
  slug: pollinations-ai-community-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-community-agents-api-openapi.yml
- filename: pollinations-ai-community-models-api-openapi.yml
  format: yaml
  label: Pollinations.ai Community Models API
  slug: pollinations-ai-community-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-community-models-api-openapi.yml
- filename: pollinations-ai-embeddings-api-openapi.yml
  format: yaml
  label: Pollinations.ai Embeddings API
  slug: pollinations-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-embeddings-api-openapi.yml
- filename: pollinations-ai-image-api-openapi.yml
  format: yaml
  label: Pollinations.ai Image API
  slug: pollinations-ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-image-api-openapi.yml
- filename: pollinations-ai-jobs-api-openapi.yml
  format: yaml
  label: Pollinations.ai Jobs API
  slug: pollinations-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-jobs-api-openapi.yml
- filename: pollinations-ai-media-pollinations-ai-api-openapi.yml
  format: yaml
  label: Pollinations.ai Media.pollinations.ai API
  slug: pollinations-ai-media-pollinations-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-media-pollinations-ai-api-openapi.yml
- filename: pollinations-ai-media-storage-api-openapi.yml
  format: yaml
  label: Pollinations.ai Media Storage API
  slug: pollinations-ai-media-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-media-storage-api-openapi.yml
- filename: pollinations-ai-models-api-openapi.yml
  format: yaml
  label: Pollinations.ai Models API
  slug: pollinations-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-models-api-openapi.yml
- filename: pollinations-ai-quests-api-openapi.yml
  format: yaml
  label: Pollinations.ai Quests API
  slug: pollinations-ai-quests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-quests-api-openapi.yml
- filename: pollinations-ai-realtime-api-openapi.yml
  format: yaml
  label: Pollinations.ai Realtime API
  slug: pollinations-ai-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-realtime-api-openapi.yml
- filename: pollinations-ai-safety-api-openapi.yml
  format: yaml
  label: Pollinations.ai Safety API
  slug: pollinations-ai-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-safety-api-openapi.yml
- filename: pollinations-ai-sandboxes-api-api-openapi.yml
  format: yaml
  label: Pollinations.ai Sandboxes API
  slug: pollinations-ai-sandboxes-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-sandboxes-api-api-openapi.yml
- filename: pollinations-ai-text-api-openapi.yml
  format: yaml
  label: Pollinations.ai Text API
  slug: pollinations-ai-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-text-api-openapi.yml
- filename: pollinations-ai-video-api-openapi.yml
  format: yaml
  label: Pollinations.ai Video API
  slug: pollinations-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-video-api-openapi.yml
- filename: pollinations-ai-x402-prepaid-keys-api-openapi.yml
  format: yaml
  label: Pollinations.ai x402 Prepaid Keys API
  slug: pollinations-ai-x402-prepaid-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-x402-prepaid-keys-api-openapi.yml
- filename: pollinations-ai-3-d-api-openapi.yml
  format: yaml
  label: Pollinations.ai 3 D API
  slug: pollinations-ai-3-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-3-d-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pollinations.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pollinations.ai secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pollinations.ai
provider_slug: pollinations-ai
scheme_count: 3
schemes:
- bearerFormat: API Key
  description: 'Secret pollinations.ai API key (sk_) sent as Authorization: Bearer YOUR_API_KEY. Declared in both OpenAPI contracts.'
  key_prefix: sk_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pollinations-ai-openapi.yml
  - openapi/pollinations-ai-media-openapi.yml
  type: http
- description: 'Documented alternative: ?key=YOUR_API_KEY. The docs say use the header whenever you can, because anyone who sees the URL can copy the key. Not declared in the OpenAPI.'
  in: query
  name: queryKey
  parameter: key
  type: apiKey
- authorization_url: https://enter.pollinations.ai/authorize
  client_id: publishable App Key (pk_)
  description: Pollinations Pay lets end users authorize a third-party app to spend from their own balance. Sending a pk_ App Key as the request credential returns 401.
  device_verification_uri: https://enter.pollinations.ai/device
  docs: https://gen.pollinations.ai/docs/tag/pollinations-pay
  flows:
  - authorizationCode (PKCE, S256)
  - deviceCode
  - implicit-style fragment flow (legacy)
  issued_credential: a scoped, temporary sk_ key (e.g. expires_in 604800); no refresh tokens
  name: pollinationsPay
  scopes:
  - profile
  - usage
  - keys
  - machines
  type: oauth2
slug: pollinations-ai-authentication
source_filename: pollinations-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gen.pollinations.ai/docs/tag/authentication\n- https://gen.pollinations.ai/llms-full.txt\n- openapi/pollinations-ai-openapi.yml\n- openapi/pollinations-ai-media-openapi.yml\ndocs: https://gen.pollinations.ai/docs/tag/authentication\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'Secret pollinations.ai API key (sk_) sent as Authorization: Bearer YOUR_API_KEY. Declared in both\n    OpenAPI contracts.'\n  key_prefix: sk_\n  sources:\n  - openapi/pollinations-ai-openapi.yml\n  - openapi/pollinations-ai-media-openapi.yml\n- name: queryKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: 'Documented alternative: ?key=YOUR_API_KEY. The docs say use the header whenever you can, because\n    anyone who sees the URL can copy the key. Not declared in the OpenAPI.'\n- name: pollinationsPay\n  type: oauth2\n\
  \  flows:\n  - authorizationCode (PKCE, S256)\n  - deviceCode\n  - implicit-style fragment flow (legacy)\n  authorization_url: https://enter.pollinations.ai/authorize\n  device_verification_uri: https://enter.pollinations.ai/device\n  client_id: publishable App Key (pk_)\n  issued_credential: a scoped, temporary sk_ key (e.g. expires_in 604800); no refresh tokens\n  scopes:\n  - profile\n  - usage\n  - keys\n  - machines\n  description: Pollinations Pay lets end users authorize a third-party app to spend from their own balance. Sending\n    a pk_ App Key as the request credential returns 401.\n  docs: https://gen.pollinations.ai/docs/tag/pollinations-pay\nother_credentials:\n- name: x402 prepaid key\n  description: Buy a prepaid sk_ key with USDC on Base, no account; generation only, other surfaces answer 403.\n  docs: https://gen.pollinations.ai/docs/tag/x402-prepaid-keys\n- name: agent run token\n  prefix: ag_\n  description: Keeps the calling key model and budget limits but never its\
  \ account permissions.\nunauthenticated:\n- Model listing endpoints (GET /models etc.)\n- Free API Classic image route at image.pollinations.ai (one image per 45 seconds per IP)\n- Public media retrieval at media.pollinations.ai\n"
source_yaml_url: https://artifacts.apis.io/pollinations-ai/authentication/pollinations-ai-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Text Generation
- Audio
- Video
- Open Source
- MCP
---
