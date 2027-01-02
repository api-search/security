---
anonymous_access: false
api_key_in: []
api_specs:
- filename: freepost-io-accounts-api-openapi.yml
  format: yaml
  label: Freepost Accounts API
  slug: freepost-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-accounts-api-openapi.yml
- filename: freepost-io-analytics-api-openapi.yml
  format: yaml
  label: Freepost Analytics API
  slug: freepost-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-analytics-api-openapi.yml
- filename: freepost-io-comments-api-openapi.yml
  format: yaml
  label: Freepost Comments API
  slug: freepost-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-comments-api-openapi.yml
- filename: freepost-io-media-api-openapi.yml
  format: yaml
  label: Freepost Media API
  slug: freepost-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-media-api-openapi.yml
- filename: freepost-io-platforms-api-openapi.yml
  format: yaml
  label: Freepost Platforms API
  slug: freepost-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-platforms-api-openapi.yml
- filename: freepost-io-posts-api-openapi.yml
  format: yaml
  label: Freepost Posts API
  slug: freepost-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-posts-api-openapi.yml
- filename: freepost-io-profile-updates-api-openapi.yml
  format: yaml
  label: Freepost Profile Updates API
  slug: freepost-io-profile-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-profile-updates-api-openapi.yml
- filename: freepost-io-publications-api-openapi.yml
  format: yaml
  label: Freepost Publications API
  slug: freepost-io-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-publications-api-openapi.yml
- filename: freepost-io-schedules-api-openapi.yml
  format: yaml
  label: Freepost Schedules API
  slug: freepost-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-schedules-api-openapi.yml
- filename: freepost-io-usage-api-openapi.yml
  format: yaml
  label: Freepost Usage API
  slug: freepost-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-usage-api-openapi.yml
- filename: freepost-io-webhooks-api-openapi.yml
  format: yaml
  label: Freepost Webhooks API
  slug: freepost-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Freepost Authentication
name_suffix: Authentication
oauth_flows: []
overview: Freepost secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Freepost
provider_slug: freepost-io
scheme_count: 2
schemes:
- description: A Freepost workspace API key. Each operation declares the required scope.
  name: WorkspaceApiKey
  scheme: bearer
  sources:
  - openapi/freepost-io-openapi.yml
  type: http
- applies_to: https://freepost.io/api/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://freepost.io/api/auth/mcp/authorize
      tokenUrl: https://freepost.io/api/auth/mcp/token
  grant_types:
  - authorization_code
  - refresh_token
  name: MCP OAuth 2.1
  pkce: S256
  registration_endpoint: https://freepost.io/api/auth/mcp/register
  sources:
  - https://freepost.io/.well-known/oauth-authorization-server
  type: oauth2
slug: freepost-io-authentication
source_filename: freepost-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/freepost-io-openapi.yml\n- https://freepost.io/developers/api\n- https://freepost.io/developers/mcp\n- https://freepost.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: WorkspaceApiKey\n  type: http\n  scheme: bearer\n  description: A Freepost workspace API key. Each operation declares the required scope.\n  sources:\n  - openapi/freepost-io-openapi.yml\n- name: MCP OAuth 2.1\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://freepost.io/api/auth/mcp/authorize\n      tokenUrl: https://freepost.io/api/auth/mcp/token\n  pkce: S256\n  registration_endpoint: https://freepost.io/api/auth/mcp/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  applies_to: https://freepost.io/api/mcp\n  sources:\n  - https://freepost.io/.well-known/oauth-authorization-server\ndocs: https://freepost.io/developers/api\n"
source_yaml_url: https://artifacts.apis.io/freepost-io/authentication/freepost-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Social Media
- Social Media Management
- Publishing
- Scheduling
- MCP
- AI Agents
- Webhook
- Analytics
- China
---
