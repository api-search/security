---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: disvideo-ai-canvas-api-openapi.yml
  format: yaml
  label: DisVideoAI Canvas API
  slug: disvideo-ai-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-canvas-api-openapi.yml
- filename: disvideo-ai-capabilities-api-openapi.yml
  format: yaml
  label: DisVideoAI Capabilities API
  slug: disvideo-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-capabilities-api-openapi.yml
- filename: disvideo-ai-generate-api-openapi.yml
  format: yaml
  label: DisVideoAI Generate API
  slug: disvideo-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-generate-api-openapi.yml
- filename: disvideo-ai-health-api-openapi.yml
  format: yaml
  label: DisVideoAI Health API
  slug: disvideo-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-health-api-openapi.yml
- filename: disvideo-ai-me-api-openapi.yml
  format: yaml
  label: DisVideoAI Me API
  slug: disvideo-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-me-api-openapi.yml
- filename: disvideo-ai-quote-api-openapi.yml
  format: yaml
  label: DisVideoAI Quote API
  slug: disvideo-ai-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-quote-api-openapi.yml
- filename: disvideo-ai-workflows-api-openapi.yml
  format: yaml
  label: DisVideoAI Workflows API
  slug: disvideo-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-workflows-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: DisVideoAI Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: DisVideoAI secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: DisVideoAI
provider_slug: disvideo-ai
scheme_count: 3
schemes:
- description: Your `sk-` API key (`sk-[A-Za-z0-9]{38}`, checksummed) presented as a Bearer token. API access is a plan right (see pricing); a plan that does not include it answers 403 `plan_required`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/disvideo-ai-openapi.yml
  type: http
- description: Your `sk-` API key in the `x-api-key` header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/disvideo-ai-openapi.yml
  type: apiKey
- description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://disvideo.ai/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://disvideo.'
  flows:
  - authorizationUrl: https://disvideo.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://disvideo.ai/api/auth/oauth2/token
  - flow: clientCredentials
    scopes: 2
    tokenUrl: https://disvideo.ai/api/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/disvideo-ai-openapi.yml
  type: oauth2
slug: disvideo-ai-authentication
source_filename: disvideo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/disvideo-ai-openapi.yml\n- https://disvideo.ai/auth.md\n- https://disvideo.ai/v1/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your `sk-` API key (`sk-[A-Za-z0-9]{38}`, checksummed) presented as a Bearer token. API access is a plan right (see pricing); a plan that does not include it answers 403 `plan_required`.\n  sources:\n  - openapi/disvideo-ai-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your `sk-` API key in the `x-api-key` header.\n  sources:\n  - openapi/disvideo-ai-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://disvideo.ai/api/auth/oauth2/authorize\n    tokenUrl: https://disvideo.ai/api/auth/oauth2/token\n\
  \    scopes: 2\n  - flow: clientCredentials\n    tokenUrl: https://disvideo.ai/api/auth/oauth2/token\n    scopes: 2\n  description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://disvideo.ai/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://disvideo.'\n  sources:\n  - openapi/disvideo-ai-openapi.yml\ndocs: https://disvideo.ai/auth.md\nkey_format: sk- + 38 base62 characters (sk-[A-Za-z0-9]{38}); last six are a checksum\nkey_policies:\n  shown_once: true\n  headers_only: true\n  expiry: 90 days by default (30 days, 1 year or never at creation); lapsed key answers 401 key_expired\n  ip_allow_list: true\n  rotation: replacement minted; old key works until revoked\noauth:\n  authorization_server: https://disvideo.ai/api/auth\n\
  \  metadata: https://disvideo.ai/.well-known/oauth-authorization-server\n  pkce: S256\n  dynamic_client_registration: RFC 7591\n  client_id_metadata_documents: true\n  resource_indicators: 'RFC 8707: https://disvideo.ai/v1 for REST, https://disvideo.ai/mcp for MCP; tokens refused by the other resource'\n  grants:\n  - authorization_code\n  - refresh_token\n  - client_credentials\n"
source_yaml_url: https://artifacts.apis.io/disvideo-ai/authentication/disvideo-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- AI Video
- Video Generation
- Image-to-Video
- Generative AI
- MCP
- Company
---
