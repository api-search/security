---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: clod-io-async-requests-api-openapi.yml
  format: yaml
  label: CLōD Async requests API
  slug: clod-io-async-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-async-requests-api-openapi.yml
- filename: clod-io-audio-api-openapi.yml
  format: yaml
  label: CLōD Audio API
  slug: clod-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-audio-api-openapi.yml
- filename: clod-io-billing-api-openapi.yml
  format: yaml
  label: CLōD Billing API
  slug: clod-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-billing-api-openapi.yml
- filename: clod-io-editor-api-openapi.yml
  format: yaml
  label: CLōD Editor API
  slug: clod-io-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-editor-api-openapi.yml
- filename: clod-io-embeddings-api-openapi.yml
  format: yaml
  label: CLōD Embeddings API
  slug: clod-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-embeddings-api-openapi.yml
- filename: clod-io-images-api-openapi.yml
  format: yaml
  label: CLōD Images API
  slug: clod-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-images-api-openapi.yml
- filename: clod-io-inference-api-openapi.yml
  format: yaml
  label: CLōD Inference API
  slug: clod-io-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-inference-api-openapi.yml
- filename: clod-io-keys-api-openapi.yml
  format: yaml
  label: CLōD Keys API
  slug: clod-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-keys-api-openapi.yml
- filename: clod-io-models-api-openapi.yml
  format: yaml
  label: CLōD Models API
  slug: clod-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-models-api-openapi.yml
- filename: clod-io-openai-compatible-api-openapi.yml
  format: yaml
  label: CLōD Open AI Compatible API
  slug: clod-io-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-openai-compatible-api-openapi.yml
- filename: clod-io-organizations-api-openapi.yml
  format: yaml
  label: CLōD Organizations API
  slug: clod-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-organizations-api-openapi.yml
- filename: clod-io-rerank-api-openapi.yml
  format: yaml
  label: CLōD Rerank API
  slug: clod-io-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-rerank-api-openapi.yml
- filename: clod-io-usage-api-openapi.yml
  format: yaml
  label: CLōD Usage API
  slug: clod-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-usage-api-openapi.yml
- filename: clod-io-video-studio-api-openapi.yml
  format: yaml
  label: CLōD Video Studio API
  slug: clod-io-video-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-video-studio-api-openapi.yml
- filename: clod-io-videos-api-openapi.yml
  format: yaml
  label: CLōD Videos API
  slug: clod-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-videos-api-openapi.yml
- filename: clod-io-webhooks-api-openapi.yml
  format: yaml
  label: CLōD Webhooks API
  slug: clod-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-webhooks-api-openapi.yml
- filename: clod-io-chat-completions-api-openapi.yml
  format: yaml
  label: CLōD Chat Completions API
  slug: clod-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-chat-completions-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: CLōD Authentication
name_suffix: Authentication
oauth_flows: []
overview: CLōD secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CLōD
provider_slug: clod-io
scheme_count: 4
schemes:
- bearerFormat: JWT
  description: 'CLōD API key sent as Authorization: Bearer <API_KEY> (the spec labels the format JWT). Same key works on every /v1 route and on the MCP server.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/clod-io-openapi.yml
  - https://api.clod.io/llms.txt
  type: http
- in: header
  name: x-api-key
  parameter: x-api-key
  sources:
  - openapi/clod-io-openapi.yml
  type: apiKey
- description: '`Authorization: Key <CLōD API key>` is accepted on the fal-compatible routes and on every /v1 route.'
  in: header
  name: fal-key
  parameter: Authorization
  sources:
  - https://api.clod.io/llms-full.txt
  type: apiKey
- applies_to: https://api.clod.io/mcp
  description: 'MCP authorization spec — OAuth 2.1 authorization code with PKCE S256 and Dynamic Client Registration; public clients (token_endpoint_auth_methods_supported none). Approval creates an API key named "MCP: <app>" in the chosen team and project.'
  flows:
    authorizationCode:
      authorizationUrl: https://api.clod.io/oauth/authorize
      registrationUrl: https://api.clod.io/oauth/register
      revocationUrl: https://api.clod.io/oauth/revoke
      scopes:
        mcp: Access the CLōD MCP server
      tokenUrl: https://api.clod.io/oauth/token
  metadata:
    authorization_server: https://api.clod.io/.well-known/oauth-authorization-server
    protected_resource: https://api.clod.io/.well-known/oauth-protected-resource
  name: mcp-oauth
  sources:
  - https://api.clod.io/.well-known/oauth-authorization-server
  - https://clod.io/docs/mcp
  type: oauth2
slug: clod-io-authentication
source_filename: clod-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.clod.io/llms.txt\ndocs: https://clod.io/docs/quickstart\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'CLōD API key sent as Authorization: Bearer <API_KEY> (the spec labels the format JWT). Same key works on every /v1 route and on the MCP server.'\n  sources:\n  - openapi/clod-io-openapi.yml\n  - https://api.clod.io/llms.txt\n- name: x-api-key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/clod-io-openapi.yml\n- name: fal-key\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: '`Authorization: Key <CLōD API key>` is accepted on the fal-compatible routes and on every /v1 route.'\n  sources:\n  - https://api.clod.io/llms-full.txt\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://api.clod.io/mcp\n  description: 'MCP authorization\
  \ spec — OAuth 2.1 authorization code with PKCE S256 and Dynamic Client Registration; public clients (token_endpoint_auth_methods_supported none). Approval creates an API key named \"MCP: <app>\" in the chosen team and project.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.clod.io/oauth/authorize\n      tokenUrl: https://api.clod.io/oauth/token\n      registrationUrl: https://api.clod.io/oauth/register\n      revocationUrl: https://api.clod.io/oauth/revoke\n      scopes:\n        mcp: Access the CLōD MCP server\n  metadata:\n    protected_resource: https://api.clod.io/.well-known/oauth-protected-resource\n    authorization_server: https://api.clod.io/.well-known/oauth-authorization-server\n  sources:\n  - https://api.clod.io/.well-known/oauth-authorization-server\n  - https://clod.io/docs/mcp\nkey_presets:\n  note: Keys made through the API can be preset api (default), read_only or billing, never full; key and usage management needs a Full-preset key of a team\
  \ owner or admin.\n  presets: [api, read_only, billing, full]\n  source: https://api.clod.io/llms-full.txt\nkey_controls:\n- per-key requests-per-minute and tokens-per-minute limits\n- daily or monthly budget per key and per project\n- model allow-list\n- IP allow-list\n- expires_at\n- strict_params\n"
source_yaml_url: https://artifacts.apis.io/clod-io/authentication/clod-io-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- Video Generation
- Image Generation
- Text-to-Speech
- Speech-to-Text
- Embeddings
- MCP
- OpenAI-Compatible
---
