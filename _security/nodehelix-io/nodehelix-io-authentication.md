---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nodehelix-io-chat-api-openapi.yml
  format: yaml
  label: NodeHelix Chat API
  slug: nodehelix-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-chat-api-openapi.yml
- filename: nodehelix-io-images-api-openapi.yml
  format: yaml
  label: NodeHelix Images API
  slug: nodehelix-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-images-api-openapi.yml
- filename: nodehelix-io-models-api-openapi.yml
  format: yaml
  label: NodeHelix Models API
  slug: nodehelix-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-models-api-openapi.yml
- filename: nodehelix-io-videos-api-openapi.yml
  format: yaml
  label: NodeHelix Videos API
  slug: nodehelix-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-videos-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: NodeHelix Authentication
name_suffix: Authentication
oauth_flows: []
overview: NodeHelix secures its APIs with http, apiKey, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: NodeHelix
provider_slug: nodehelix-io
scheme_count: 4
schemes:
- applies_to: AI Gateway /api/v1/*
  description: 'A NodeHelix API key: `Authorization: Bearer nh_sk_...`. Create keys in the dashboard.'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/nodehelix-io-openapi.yml
  - https://nodehelix.io/docs/authentication
  type: http
- description: 'The Anthropic Messages endpoints (/api/v1/messages and /v1/messages) also accept x-api-key: nh_sk_... with anthropic-version: 2023-06-01.'
  header: x-api-key
  in: header
  name: AnthropicApiKey
  sources:
  - https://nodehelix.io/docs/authentication
  type: apiKey
- applies_to: MCP https://nodehelix.io/mcp
  description: OAuth 2.1 authorization code flow with PKCE for MCP clients; access token is a scoped nh_ag_ bearer token valid one hour with rotating refresh token. Dynamic client registration at https://nodehelix.io/api/oauth/register.
  flows:
    authorizationCode:
      authorizationUrl: https://nodehelix.io/api/oauth/authorize
      pkce: S256 required
      tokenUrl: https://nodehelix.io/api/oauth/token
  name: AgentOAuth
  scopes:
  - read
  - compute
  - compute:destructive
  - ssh
  - images
  - ai
  - billing
  - tickets
  sources:
  - https://nodehelix.io/.well-known/oauth-authorization-server
  - https://nodehelix.io/skill.md
  type: oauth2
- description: Device authorization for headless agents; user approves at /dashboard/agents/authorize; long-poll with wait_seconds up to 50 returns an nh_ag_ token.
  flows:
    deviceCode:
      deviceAuthorizationUrl: https://nodehelix.io/api/agents/device-auth
      tokenUrl: https://nodehelix.io/api/agents/device-auth/token
  name: AgentDeviceAuthorization
  sources:
  - https://nodehelix.io/docs/agents
  type: oauth2
slug: nodehelix-io-authentication
source_filename: nodehelix-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nodehelix.io/docs/authentication; https://nodehelix.io/docs/agents; https://nodehelix.io/.well-known/oauth-authorization-server; openapi/nodehelix-io-openapi.yml\ndocs: https://nodehelix.io/docs/authentication\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: 'A NodeHelix API key: `Authorization: Bearer nh_sk_...`. Create keys in the dashboard.'\n  applies_to: AI Gateway /api/v1/*\n  sources:\n  - openapi/nodehelix-io-openapi.yml\n  - https://nodehelix.io/docs/authentication\n- name: AnthropicApiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: 'The Anthropic Messages endpoints (/api/v1/messages and /v1/messages) also accept x-api-key: nh_sk_... with anthropic-version: 2023-06-01.'\n  sources:\n  - https://nodehelix.io/docs/authentication\n- name: AgentOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl:\
  \ https://nodehelix.io/api/oauth/authorize\n      tokenUrl: https://nodehelix.io/api/oauth/token\n      pkce: S256 required\n  description: OAuth 2.1 authorization code flow with PKCE for MCP clients; access token is a scoped nh_ag_ bearer token valid one hour with rotating refresh token. Dynamic client registration at https://nodehelix.io/api/oauth/register.\n  applies_to: MCP https://nodehelix.io/mcp\n  scopes:\n  - read\n  - compute\n  - compute:destructive\n  - ssh\n  - images\n  - ai\n  - billing\n  - tickets\n  sources:\n  - https://nodehelix.io/.well-known/oauth-authorization-server\n  - https://nodehelix.io/skill.md\n- name: AgentDeviceAuthorization\n  type: oauth2\n  flows:\n    deviceCode:\n      deviceAuthorizationUrl: https://nodehelix.io/api/agents/device-auth\n      tokenUrl: https://nodehelix.io/api/agents/device-auth/token\n  description: Device authorization for headless agents; user approves at /dashboard/agents/authorize; long-poll with wait_seconds up to 50 returns\
  \ an nh_ag_ token.\n  sources:\n  - https://nodehelix.io/docs/agents\nkey_prefixes:\n  nh_sk_: AI Gateway API key\n  nh_ag_: scoped personal agent token\nkey_management: Keys stored as SHA-256 hashes; optional monthly_budget_idr cap per key; revocation is immediate (next request returns 401).\n"
source_yaml_url: https://artifacts.apis.io/nodehelix-io/authentication/nodehelix-io-authentication.yml
summary_line: http/apiKey/oauth2 · 4 schemes
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- OpenAI-Compatible
- Cloud
- VPS
- MCP
- Image Generation
- Video Generation
- Indonesia
---
