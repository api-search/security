---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: glimpze-io-public-api-openapi.yml
  format: yaml
  label: Glimpze Public API
  slug: glimpze-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimpze-io/openapi/glimpze-io-public-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Glimpze Authentication
name_suffix: Authentication
oauth_flows: []
overview: Glimpze secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Glimpze
provider_slug: glimpze-io
scheme_count: 3
schemes:
- description: '`Authorization: Bearer glz_live_…`. The preferred form, and the one MCP hosts and most

    agent runtimes send.'
  name: ApiKeyBearer
  scheme: bearer
  sources:
  - openapi/glimpze-io-openapi.yml
  type: http
- description: 'The existing Glimpze convention. Identical in effect to the bearer form. If both headers

    are present, `x-api-key` wins.'
  in: header
  name: ApiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/glimpze-io-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: Resource-bound OAuth access with current explicit project or account consent. Account authority is never inherited from project consent.
  name: DelegatedBearer
  scheme: bearer
  sources:
  - openapi/glimpze-io-openapi.yml
  type: http
slug: glimpze-io-authentication
source_filename: glimpze-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.glimpze.io/docs/rest-api\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer glz_live_…`. The preferred form, and the one MCP hosts and most\n\n    agent runtimes send.'\n  sources:\n  - openapi/glimpze-io-openapi.yml\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'The existing Glimpze convention. Identical in effect to the bearer form. If both headers\n\n    are present, `x-api-key` wins.'\n  sources:\n  - openapi/glimpze-io-openapi.yml\n- name: DelegatedBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Resource-bound OAuth access with current explicit project or account consent. Account authority is never inherited from project consent.\n  sources:\n  - openapi/glimpze-io-openapi.yml\ndocs: https://www.glimpze.io/docs/rest-api\n\
  key_prefix: glz_live_\nnotes:\n- Keys are created under Integrations > API keys by the account owner; each key belongs to one project and carries an explicit scope list. \"Write scopes do not include read.\"\n- Send the key as a bearer token in the Authorization header. The x-api-key header also works and takes precedence if both are present.\n- Requests for a different project fail with 403 api_key_wrong_project.\n- The MCP server accepts the same keys, or an OAuth sign-in; its protected-resource metadata names a Supabase authorization server.\noauth_protected_resource:\n  url: https://api.glimpze.io/functions/v1/mcp/.well-known/oauth-protected-resource\n  http_status: 200\n  authorization_servers:\n  - https://fdituzopgqvgdwcdhlkz.supabase.co/auth/v1\n  scopes_supported:\n  - email\n  bearer_methods_supported:\n  - header\n"
source_yaml_url: https://artifacts.apis.io/glimpze-io/authentication/glimpze-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Live Chat
- Video Chat
- Customer Service
- Conversational AI
- Sales Engagement
- Website Widgets
- MCP
---
