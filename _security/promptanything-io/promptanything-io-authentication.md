---
anonymous_access: false
api_key_in: []
api_specs:
- filename: promptanything-io-balance-api-openapi.yml
  format: yaml
  label: Prompt Anything Balance API
  slug: promptanything-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-balance-api-openapi.yml
- filename: promptanything-io-improve-api-openapi.yml
  format: yaml
  label: Prompt Anything Improve API
  slug: promptanything-io-improve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-improve-api-openapi.yml
- filename: promptanything-io-prompts-api-openapi.yml
  format: yaml
  label: Prompt Anything Prompts API
  slug: promptanything-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-prompts-api-openapi.yml
- filename: promptanything-io-runs-api-openapi.yml
  format: yaml
  label: Prompt Anything Runs API
  slug: promptanything-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-runs-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prompt Anything Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prompt Anything secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Prompt Anything
provider_slug: promptanything-io
scheme_count: 2
schemes:
- description: Prompt Anything API key, pa_live_...
  header: 'Authorization: Bearer pa_live_YOUR_KEY'
  key_prefix: pa_live_
  name: bearerAuth
  notes: Server-side only, browsers cannot call the API (no CORS). A key whose calls mostly fail (more than half of 50 or more calls in an hour) is paused. An optional daily credit cap per key is set on the Developers page.
  scheme: bearer
  sources:
  - openapi/promptanything-io-openapi.yml
  - https://www.promptanything.io/docs/api
  type: http
  where_to_get: Create a key on the Developers page and send it with every request. Keep it on your server.
- applies_to: https://www.promptanything.io/mcp
  authorization_endpoint: https://zugiuxtpyplytqdreokq.supabase.co/auth/v1/oauth/authorize
  authorization_server: https://zugiuxtpyplytqdreokq.supabase.co/auth/v1
  description: Sign in with Prompt Anything (OAuth 2.0 with dynamic discovery) for the MCP server; calls use the user's plan. An API key as the bearer token is also accepted on the MCP server and uses credits.
  grant_types:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  protected_resource_metadata: https://www.promptanything.io/.well-known/oauth-protected-resource
  registration_endpoint: https://zugiuxtpyplytqdreokq.supabase.co/auth/v1/oauth/clients/register
  scopes_advertised:
  - openid
  - profile
  - email
  - phone
  - offline_access
  sources:
  - https://www.promptanything.io/docs/connect
  - https://www.promptanything.io/.well-known/oauth-authorization-server
  type: oauth2
slug: promptanything-io-authentication
source_filename: promptanything-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.promptanything.io/docs/api\ndocs: https://www.promptanything.io/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Prompt Anything API key, pa_live_...\n  key_prefix: pa_live_\n  header: 'Authorization: Bearer pa_live_YOUR_KEY'\n  where_to_get: Create a key on the Developers page and send it with every request. Keep it on your server.\n  notes: Server-side only, browsers cannot call the API (no CORS). A key whose calls mostly fail (more than half of 50 or more calls in an hour) is paused. An optional daily credit cap per key is set on the Developers page.\n  sources:\n  - openapi/promptanything-io-openapi.yml\n  - https://www.promptanything.io/docs/api\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://www.promptanything.io/mcp\n  description: Sign in with Prompt Anything (OAuth 2.0 with dynamic discovery) for the MCP server; calls\
  \ use the user's plan. An API key as the bearer token is also accepted on the MCP server and uses credits.\n  protected_resource_metadata: https://www.promptanything.io/.well-known/oauth-protected-resource\n  authorization_server: https://zugiuxtpyplytqdreokq.supabase.co/auth/v1\n  authorization_endpoint: https://zugiuxtpyplytqdreokq.supabase.co/auth/v1/oauth/authorize\n  registration_endpoint: https://zugiuxtpyplytqdreokq.supabase.co/auth/v1/oauth/clients/register\n  grant_types: [authorization_code, refresh_token]\n  scopes_advertised: [openid, profile, email, phone, offline_access]\n  sources:\n  - https://www.promptanything.io/docs/connect\n  - https://www.promptanything.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/promptanything-io/authentication/promptanything-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Prompt Engineering
- Artificial Intelligence
- Generative AI
- LLM
- MCP
- Productivity
- Webhook
---
