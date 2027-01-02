---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: billybot-ai-authentication-api-openapi.yml
  format: yaml
  label: BillyBot Authentication API
  slug: billybot-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-authentication-api-openapi.yml
- filename: billybot-ai-cutting-plans-api-openapi.yml
  format: yaml
  label: BillyBot Cutting plans API
  slug: billybot-ai-cutting-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-cutting-plans-api-openapi.yml
- filename: billybot-ai-editor-api-openapi.yml
  format: yaml
  label: BillyBot Editor API
  slug: billybot-ai-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-editor-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BillyBot Authentication
name_suffix: Authentication
oauth_flows: []
overview: BillyBot secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BillyBot
provider_slug: billybot-ai
scheme_count: 3
schemes:
- description: Your API key. Server-side only.
  in: header
  name: apiKey
  notes: 'Exchange the key for a short-lived token from your server: "the key never goes to a browser." Test keys are free by email.'
  parameter: X-API-Key
  sources:
  - openapi/billybot-ai-floor-plan-api-openapi.yml
  type: apiKey
- description: A token from `POST /api/embed/v1/token`.
  name: token
  notes: '"A token lasts 15 minutes unless you ask for longer, and 1 hour at most."'
  scheme: bearer
  sources:
  - openapi/billybot-ai-floor-plan-api-openapi.yml
  type: http
- applies_to: https://app.billybot.ai/api/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://app.billybot.ai/api/assistant-oauth/authorize
      registrationUrl: https://app.billybot.ai/api/assistant-oauth/register
      tokenUrl: https://app.billybot.ai/api/assistant-oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce: S256
  scopes_ref: scopes/billybot-ai-scopes.yml
  sources:
  - https://app.billybot.ai/.well-known/oauth-authorization-server
  - https://app.billybot.ai/.well-known/oauth-protected-resource
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
slug: billybot-ai-authentication
source_filename: billybot-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/billybot-ai-floor-plan-api-openapi.yml\n- https://app.billybot.ai/developers\n- https://app.billybot.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your API key. Server-side only.\n  sources:\n  - openapi/billybot-ai-floor-plan-api-openapi.yml\n  notes: 'Exchange the key for a short-lived token from your server: \"the key never goes to a browser.\" Test keys are free by email.'\n- name: token\n  type: http\n  scheme: bearer\n  description: A token from `POST /api/embed/v1/token`.\n  sources:\n  - openapi/billybot-ai-floor-plan-api-openapi.yml\n  notes: '\"A token lasts 15 minutes unless you ask for longer, and 1 hour at most.\"'\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://app.billybot.ai/api/mcp\n  flows:\n    authorizationCode:\n\
  \      authorizationUrl: https://app.billybot.ai/api/assistant-oauth/authorize\n      tokenUrl: https://app.billybot.ai/api/assistant-oauth/token\n      registrationUrl: https://app.billybot.ai/api/assistant-oauth/register\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  scopes_ref: scopes/billybot-ai-scopes.yml\n  sources:\n  - https://app.billybot.ai/.well-known/oauth-authorization-server\n  - https://app.billybot.ai/.well-known/oauth-protected-resource\ndocs: https://app.billybot.ai/developers\n"
source_yaml_url: https://artifacts.apis.io/billybot-ai/authentication/billybot-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Flooring
- Construction
- Quoting
- Estimating
- Invoicing
- Artificial Intelligence
- MCP
- Small Business
- United Kingdom
---
