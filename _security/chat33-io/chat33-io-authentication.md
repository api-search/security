---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: chat33-io-account-api-openapi.yml
  format: yaml
  label: Chat33 Account API
  slug: chat33-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-account-api-openapi.yml
- filename: chat33-io-accounts-api-openapi.yml
  format: yaml
  label: Chat33 Accounts API
  slug: chat33-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-accounts-api-openapi.yml
- filename: chat33-io-analytics-api-openapi.yml
  format: yaml
  label: Chat33 Analytics API
  slug: chat33-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-analytics-api-openapi.yml
- filename: chat33-io-api-keys-api-openapi.yml
  format: yaml
  label: Chat33 API Keys API
  slug: chat33-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-api-keys-api-openapi.yml
- filename: chat33-io-approvals-api-openapi.yml
  format: yaml
  label: Chat33 Approvals API
  slug: chat33-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-approvals-api-openapi.yml
- filename: chat33-io-comments-api-openapi.yml
  format: yaml
  label: Chat33 Comments API
  slug: chat33-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-comments-api-openapi.yml
- filename: chat33-io-connect-api-openapi.yml
  format: yaml
  label: Chat33 Connect API
  slug: chat33-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-connect-api-openapi.yml
- filename: chat33-io-flows-api-openapi.yml
  format: yaml
  label: Chat33 Flows API
  slug: chat33-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-flows-api-openapi.yml
- filename: chat33-io-inbox-api-openapi.yml
  format: yaml
  label: Chat33 Inbox API
  slug: chat33-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-inbox-api-openapi.yml
- filename: chat33-io-media-api-openapi.yml
  format: yaml
  label: Chat33 Media API
  slug: chat33-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-media-api-openapi.yml
- filename: chat33-io-posts-api-openapi.yml
  format: yaml
  label: Chat33 Posts API
  slug: chat33-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-posts-api-openapi.yml
- filename: chat33-io-webhooks-api-openapi.yml
  format: yaml
  label: Chat33 Webhooks API
  slug: chat33-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Chat33 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chat33 secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Chat33
provider_slug: chat33-io
scheme_count: 2
schemes:
- description: 'API key with `sk_live_` prefix. Generate one in Settings → API Keys. Default scopes: `posts:read`, `posts:write`, `media:write`, `accounts:read`, `accounts:write`, `flows:read`, `flows:write`. `connect:write` (connect your users'' own social accounts through the developer connect API) is never granted by default — tick "Connect your users'' accounts" explicitly when creating the key. `inbox:read`, `'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/chat33-io-openapi.yml
  type: apiKey
- description: 'The MCP server advertises OAuth via RFC 9728 protected-resource metadata (authorization_servers: https://chat33.io); clients that support OAuth sign in through the browser. Clients without OAuth send an sk_live_ API key as x-api-key or Authorization: Bearer.'
  metadata: https://chat33.io/.well-known/oauth-protected-resource
  name: OAuth (MCP browser sign-in)
  sources:
  - https://chat33.io/mcp
  - https://chat33.io/.well-known/oauth-protected-resource
  surface: https://chat33.io/api/mcp/mcp
  type: oauth2
slug: chat33-io-authentication
source_filename: chat33-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://chat33.io/mcp\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'API key with `sk_live_` prefix. Generate one in Settings → API Keys. Default scopes: `posts:read`, `posts:write`, `media:write`, `accounts:read`, `accounts:write`, `flows:read`, `flows:write`.\n    `connect:write` (connect your users'' own social accounts through the developer connect API) is never granted by default — tick \"Connect your users'' accounts\" explicitly when creating the key. `inbox:read`,\n    `'\n  sources:\n  - openapi/chat33-io-openapi.yml\n- name: OAuth (MCP browser sign-in)\n  type: oauth2\n  surface: https://chat33.io/api/mcp/mcp\n  description: 'The MCP server advertises OAuth via RFC 9728 protected-resource metadata (authorization_servers: https://chat33.io); clients that support OAuth sign in through the browser.\
  \ Clients without\n    OAuth send an sk_live_ API key as x-api-key or Authorization: Bearer.'\n  metadata: https://chat33.io/.well-known/oauth-protected-resource\n  sources:\n  - https://chat33.io/mcp\n  - https://chat33.io/.well-known/oauth-protected-resource\ndocs: https://chat33.io/mcp\napi_key_prefix: sk_live_\n"
source_yaml_url: https://artifacts.apis.io/chat33-io/authentication/chat33-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Social Media
- Instagram
- DM Automation
- Social Media Scheduling
- Chatbots
- MCP
- Marketing Automation
---
