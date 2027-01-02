---
anonymous_access: false
api_key_in: []
api_specs:
- filename: martllm-openapi.yml
  format: yaml
  label: MartLLM API
  slug: martllm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/martllm/openapi/martllm-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MartLLM Authentication
name_suffix: Authentication
oauth_flows: []
overview: MartLLM secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MartLLM
provider_slug: martllm
scheme_count: 3
schemes:
- key_prefix: mart_ (keys made before 2026-12-17 start with ull_)
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/martllm-openapi.yml
  type: http
- description: The same key in Anthropic's header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/martllm-openapi.yml
  type: apiKey
- dynamic_client_registration: advertised
  flow: authorizationCode
  name: mcpConnect
  pkce: S256
  resource: https://api.martllm.com/mcp/connect
  scopes:
  - mcp
  sources:
  - https://api.martllm.com/.well-known/oauth-authorization-server
  type: oauth2
slug: martllm-authentication
source_filename: martllm-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://martllm.com/docs/authentication\n- https://martllm.com/openapi.json\n- https://api.martllm.com/.well-known/oauth-authorization-server\ndocs: https://martllm.com/docs/authentication\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  key_prefix: mart_ (keys made before 2026-12-17 start with ull_)\n  sources:\n  - openapi/martllm-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same key in Anthropic's header.\n  sources:\n  - openapi/martllm-openapi.yml\n- name: mcpConnect\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  scopes:\n  - mcp\n  resource: https://api.martllm.com/mcp/connect\n  dynamic_client_registration: advertised\n  sources:\n  - https://api.martllm.com/.well-known/oauth-authorization-server\nkeyless:\n- listModels\n- listModelAliases\n- listPublicPrices\n- https://api.martllm.com/mcp/public\n\
  per_key_controls:\n- spend limit\n- daily limit\n- rate limit\n- request saving\n- routing setting\n"
source_yaml_url: https://artifacts.apis.io/martllm/authentication/martllm-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- API Marketplace
- LLM
- Image Generation
- Video Generation
- Image-to-Video
- Music
- Speech
- Audio
- Video
- MCP
- Developers
- Creators
---
