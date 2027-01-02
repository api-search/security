---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryrender-ai-account-api-openapi.yml
  format: yaml
  label: Render Account API
  slug: tryrender-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-account-api-openapi.yml
- filename: tryrender-ai-actions-api-openapi.yml
  format: yaml
  label: Render Actions API
  slug: tryrender-ai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-actions-api-openapi.yml
- filename: tryrender-ai-ads-api-openapi.yml
  format: yaml
  label: Render Ads API
  slug: tryrender-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-ads-api-openapi.yml
- filename: tryrender-ai-assets-api-openapi.yml
  format: yaml
  label: Render Assets API
  slug: tryrender-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-assets-api-openapi.yml
- filename: tryrender-ai-brands-api-openapi.yml
  format: yaml
  label: Render Brands API
  slug: tryrender-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-brands-api-openapi.yml
- filename: tryrender-ai-cards-api-openapi.yml
  format: yaml
  label: Render Cards API
  slug: tryrender-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-cards-api-openapi.yml
- filename: tryrender-ai-chats-api-openapi.yml
  format: yaml
  label: Render Chats API
  slug: tryrender-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-chats-api-openapi.yml
- filename: tryrender-ai-generations-api-openapi.yml
  format: yaml
  label: Render Generations API
  slug: tryrender-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-generations-api-openapi.yml
- filename: tryrender-ai-models-api-openapi.yml
  format: yaml
  label: Render Models API
  slug: tryrender-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-models-api-openapi.yml
- filename: tryrender-ai-products-api-openapi.yml
  format: yaml
  label: Render Products API
  slug: tryrender-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-products-api-openapi.yml
- filename: tryrender-ai-uploads-api-openapi.yml
  format: yaml
  label: Render Uploads API
  slug: tryrender-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-uploads-api-openapi.yml
- filename: tryrender-ai-webhooks-api-openapi.yml
  format: yaml
  label: Render Webhooks API
  slug: tryrender-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Render Authentication
name_suffix: Authentication
oauth_flows: []
overview: Render secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Render
provider_slug: tryrender-ai
scheme_count: 2
schemes:
- description: An API key from the API & MCP page of your Render account (`rk_live_…`). It spends the account's credits, so treat it like a password.
  key_prefix: rk_live_
  name: bearerAuth
  notes: Up to 20 active keys; shown once, stored hashed; per-key per-request credit ceiling (default 3,000, at most 15,000); a key cannot mint another key; revocation is immediate.
  scheme: bearer
  sources:
  - openapi/tryrender-ai-openapi.yml
  - https://tryrender.ai/docs/api
  type: http
- applies_to: https://tryrender.ai/api/mcp
  description: 'OAuth 2.1 for MCP clients: dynamic client registration (RFC 7591), authorization code + PKCE (S256), refresh tokens, revocation (RFC 7009); discovery via RFC 9728 and RFC 8414 documents.'
  flows:
    authorizationCode:
      authorizationUrl: https://tryrender.ai/oauth/authorize
      refreshUrl: https://tryrender.ai/oauth/token
      scopes:
        ads: Make and manage ads on the account
      tokenUrl: https://tryrender.ai/oauth/token
  name: mcpOAuth
  registration_endpoint: https://tryrender.ai/oauth/register
  revocation_endpoint: https://tryrender.ai/oauth/revoke
  sources:
  - https://tryrender.ai/docs/api
  - https://tryrender.ai/.well-known/oauth-authorization-server
  type: oauth2
slug: tryrender-ai-authentication
source_filename: tryrender-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tryrender.ai/docs/api\ndocs: https://tryrender.ai/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key from the API & MCP page of your Render account (`rk_live_…`). It spends the account's credits, so treat it like a password.\n  key_prefix: rk_live_\n  notes: Up to 20 active keys; shown once, stored hashed; per-key per-request credit ceiling (default 3,000, at most 15,000); a key cannot mint another key; revocation is immediate.\n  sources:\n  - openapi/tryrender-ai-openapi.yml\n  - https://tryrender.ai/docs/api\n- name: mcpOAuth\n  type: oauth2\n  description: 'OAuth 2.1 for MCP clients: dynamic client registration (RFC 7591), authorization code + PKCE (S256), refresh tokens, revocation (RFC 7009); discovery via RFC 9728 and RFC 8414 documents.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://tryrender.ai/oauth/authorize\n\
  \      tokenUrl: https://tryrender.ai/oauth/token\n      refreshUrl: https://tryrender.ai/oauth/token\n      scopes:\n        ads: Make and manage ads on the account\n  registration_endpoint: https://tryrender.ai/oauth/register\n  revocation_endpoint: https://tryrender.ai/oauth/revoke\n  applies_to: https://tryrender.ai/api/mcp\n  sources:\n  - https://tryrender.ai/docs/api\n  - https://tryrender.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/tryrender-ai/authentication/tryrender-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Advertising
- Marketing
- Artificial Intelligence
- Video Generation
- Social Media
- Small Business
- MCP
- Video Ads
- Social media ads
---
