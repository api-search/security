---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fundup-ai-account-api-openapi.yml
  format: yaml
  label: Fundup AI Account API
  slug: fundup-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-account-api-openapi.yml
- filename: fundup-ai-companies-api-openapi.yml
  format: yaml
  label: Fundup AI Companies API
  slug: fundup-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-companies-api-openapi.yml
- filename: fundup-ai-legacy-api-openapi.yml
  format: yaml
  label: Fundup AI Legacy API
  slug: fundup-ai-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-legacy-api-openapi.yml
- filename: fundup-ai-signals-api-openapi.yml
  format: yaml
  label: Fundup AI Signals API
  slug: fundup-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-signals-api-openapi.yml
- filename: fundup-ai-webhooks-api-openapi.yml
  format: yaml
  label: Fundup AI Webhooks API
  slug: fundup-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fundup AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fundup AI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Fundup AI
provider_slug: fundup-ai
scheme_count: 2
schemes:
- description: 'Your API key: Authorization: Bearer fua_live_...'
  name: bearer
  scheme: bearer
  sources:
  - openapi/fundup-ai-openapi.yml
  type: http
- description: Your API key in the x-api-key header
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/fundup-ai-openapi.yml
  type: apiKey
slug: fundup-ai-authentication
source_filename: fundup-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://fundup.ai/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Your API key: Authorization: Bearer fua_live_...'\n  sources:\n  - openapi/fundup-ai-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your API key in the x-api-key header\n  sources:\n  - openapi/fundup-ai-openapi.yml\ndocs: https://fundup.ai/docs/authentication\nderived_from: openapi/fundup-ai-openapi.yml\nkey_format:\n  prefix: fua_live_\n  legacy_prefix: fd_live_sk_\n  text: Keys look like fua_live_ followed by 32 letters and digits. Keys made before December 2026 start with fd_live_sk_ and keep working.\nkey_management:\n  plan_required: Business\n  max_active_keys: 10\n  storage: Fundup AI keeps only a hash and its first characters\n  rotation: 'To rotate: create a new key, deploy it, then revoke\
  \ the old one in the app. A revoked key stops working within a minute.'\n  first_call: GET /v1/usage\nerrors:\n  '401': unauthorized (missing, unknown or revoked key)\n  '403': forbidden_plan (account without Business)\nmcp:\n  endpoint: https://fundup.ai/mcp\n  methods:\n  - oauth2 authorization_code + PKCE (S256) with dynamic client registration\n  - API key as bearer token for clients that take a header\n  authorization_server_metadata: https://fundup.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://fundup.ai/.well-known/oauth-protected-resource/mcp\n  scopes:\n  - mcp\n"
source_yaml_url: https://artifacts.apis.io/fundup-ai/authentication/fundup-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Funding Data
- Sales Intelligence
- Lead Generation
- B2B Data
- MCP
- Webhook
- Startups
---
