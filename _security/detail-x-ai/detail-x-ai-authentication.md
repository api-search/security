---
anonymous_access: false
api_key_in: []
api_specs:
- filename: detail-x-ai-openapi.yml
  format: yaml
  label: Detail-X Public API
  slug: detail-x-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detail-x-ai/openapi/detail-x-ai-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Detail-X Authentication
name_suffix: Authentication
oauth_flows: []
overview: Detail-X secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Detail-X
provider_slug: detail-x-ai
scheme_count: 2
schemes:
- bearerFormat: sk_...
  header: 'Authorization: Bearer YOUR_API_KEY'
  name: ApiKeyBearer
  notes: Keys use your account and credits; store them on the server, never in a URL, browser bundle or logs. Keys cannot manage payments, subscriptions, identities or other keys. Optional per-task and daily credit limits per key.
  permissions:
  - read
  - upload
  - generate
  - delete
  scheme: bearer
  sources:
  - openapi/detail-x-ai-openapi.yml
  type: http
- dynamic_client_registration: https://www.detail-x.ai/api/v1/mcp-oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.detail-x.ai/api/v1/mcp-oauth/authorize
      scopes:
        mcp: MCP access
      tokenUrl: https://www.detail-x.ai/api/v1/mcp-oauth/token
  name: MCP OAuth
  pkce: S256
  sources:
  - https://www.detail-x.ai/.well-known/oauth-authorization-server
  surface: https://www.detail-x.ai/api/v1/mcp/
  type: oauth2
slug: detail-x-ai-authentication
source_filename: detail-x-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.detail-x.ai/help/api/authentication\n- openapi/detail-x-ai-openapi.yml\n- https://www.detail-x.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  bearerFormat: sk_...\n  sources:\n  - openapi/detail-x-ai-openapi.yml\n  header: 'Authorization: Bearer YOUR_API_KEY'\n  permissions:\n  - read\n  - upload\n  - generate\n  - delete\n  notes: Keys use your account and credits; store them on the server, never in a URL, browser bundle or logs. Keys cannot\n    manage payments, subscriptions, identities or other keys. Optional per-task and daily credit limits per key.\n- name: MCP OAuth\n  type: oauth2\n  surface: https://www.detail-x.ai/api/v1/mcp/\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.detail-x.ai/api/v1/mcp-oauth/authorize\n      tokenUrl: https://www.detail-x.ai/api/v1/mcp-oauth/token\n\
  \      scopes:\n        mcp: MCP access\n  pkce: S256\n  dynamic_client_registration: https://www.detail-x.ai/api/v1/mcp-oauth/register\n  sources:\n  - https://www.detail-x.ai/.well-known/oauth-authorization-server\ndocs: https://www.detail-x.ai/help/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/detail-x-ai/authentication/detail-x-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Video
- Video Upscaling
- Artificial Intelligence
- Super Resolution
- Frame Interpolation
- Media Processing
- MCP
---
