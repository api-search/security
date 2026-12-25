---
anonymous_access: false
api_key_in: []
api_specs:
- filename: livecore-ai-misc-api-openapi.yml
  format: yaml
  label: Levea Misc API
  slug: livecore-ai-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livecore-ai/openapi/livecore-ai-misc-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Levea Authentication
name_suffix: Authentication
oauth_flows: []
overview: Levea declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Levea
provider_slug: livecore-ai
scheme_count: 4
schemes:
- applies_to: hosted MCP server https://api.livecore.ai/api/v1/misc/mcp
  authorization_url: https://api.livecore.ai/api/v1/misc/oauth/authorize
  dynamic_client_registration: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  metadata:
    authorization_server: https://api.livecore.ai/.well-known/oauth-authorization-server
    protected_resource: https://api.livecore.ai/.well-known/oauth-protected-resource/api/v1/misc/mcp
  name: oauth2
  pkce: S256
  registration_url: https://api.livecore.ai/api/v1/misc/oauth/register
  revocation_url: https://api.livecore.ai/api/v1/misc/oauth/revoke
  scopes:
  - levea
  - levea:read
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://api.livecore.ai/api/v1/misc/oauth/token
  type: oauth2
- description: 'Authorization: Bearer <your Levea API key>. Create a key in the web studio (account menu → API keys).'
  name: apiKeyBearer
  scheme: bearer
  type: http
- in: header
  name: apiKeyHeader
  parameter: x-levea-api-key
  type: apiKey
- in: query
  name: apiKeyQuery
  parameter: apiKey
  type: apiKey
slug: livecore-ai-authentication
source_filename: livecore-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dev.livecore.ai/llms-full.txt\ndocs: https://dev.livecore.ai/llms.txt\nname: Levea authentication\nnote: The published OpenAPI (openapi.json) declares no securitySchemes, although its 401 response says \"Check your Levea API key\". The schemes below come from the docs and from the OAuth metadata documents the provider publishes.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  applies_to: hosted MCP server https://api.livecore.ai/api/v1/misc/mcp\n  authorization_url: https://api.livecore.ai/api/v1/misc/oauth/authorize\n  token_url: https://api.livecore.ai/api/v1/misc/oauth/token\n  revocation_url: https://api.livecore.ai/api/v1/misc/oauth/revoke\n  registration_url: https://api.livecore.ai/api/v1/misc/oauth/register\n  dynamic_client_registration: true\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n\
  \  scopes: [levea, 'levea:read']\n  metadata:\n    authorization_server: https://api.livecore.ai/.well-known/oauth-authorization-server\n    protected_resource: https://api.livecore.ai/.well-known/oauth-protected-resource/api/v1/misc/mcp\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <your Levea API key>. Create a key in the web studio (account menu → API keys).'\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-levea-api-key\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: apiKey\nunauthenticated_response: '401 with WWW-Authenticate: Bearer realm=\"levea\", resource_metadata=\"https://api.livecore.ai/.well-known/oauth-protected-resource/api/v1/misc/mcp\", scope=\"levea\" (per https://github.com/brajendrak00068/agentic-ai-video-production/blob/main/mcp-server/README.md)'\nenv_vars: [LEVEA_API_KEY, LEVEA_API_URL]\n"
source_yaml_url: https://artifacts.apis.io/livecore-ai/authentication/livecore-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Video Editing
- Artificial Intelligence
- AI Agents
- MCP
- Captions
- Media
- OAuth
---
