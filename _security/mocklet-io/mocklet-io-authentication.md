---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mocklet-io-admin-api-openapi.yml
  format: yaml
  label: Mocklet Admin API
  slug: mocklet-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-admin-api-openapi.yml
- filename: mocklet-io-auth-api-openapi.yml
  format: yaml
  label: Mocklet Auth API
  slug: mocklet-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-auth-api-openapi.yml
- filename: mocklet-io-contracts-api-openapi.yml
  format: yaml
  label: Mocklet Contracts API
  slug: mocklet-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-contracts-api-openapi.yml
- filename: mocklet-io-management-api-openapi.yml
  format: yaml
  label: Mocklet Management API
  slug: mocklet-io-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-management-api-openapi.yml
- filename: mocklet-io-oauth-api-openapi.yml
  format: yaml
  label: Mocklet OAuth API
  slug: mocklet-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-oauth-api-openapi.yml
- filename: mocklet-io-runner-api-openapi.yml
  format: yaml
  label: Mocklet Runner API
  slug: mocklet-io-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-runner-api-openapi.yml
- filename: mocklet-io-setup-api-openapi.yml
  format: yaml
  label: Mocklet Setup API
  slug: mocklet-io-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-setup-api-openapi.yml
- filename: mocklet-io-sharing-api-openapi.yml
  format: yaml
  label: Mocklet Sharing API
  slug: mocklet-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-sharing-api-openapi.yml
- filename: mocklet-io-stats-api-openapi.yml
  format: yaml
  label: Mocklet Stats API
  slug: mocklet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-stats-api-openapi.yml
- filename: mocklet-io-templates-api-openapi.yml
  format: yaml
  label: Mocklet Templates API
  slug: mocklet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-templates-api-openapi.yml
- filename: mocklet-io-workspaces-api-openapi.yml
  format: yaml
  label: Mocklet Workspaces API
  slug: mocklet-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-workspaces-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: Mocklet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mocklet secures its APIs with http, apiKey, and oauth2 across 7 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mocklet
provider_slug: mocklet-io
scheme_count: 7
schemes:
- bearerFormat: JWT
  description: JWT bearer token returned by `/api/v1/auth/login`.
  name: userJwtAuth
  scheme: bearer
  sources:
  - openapi/mocklet-io-openapi.yml
  type: http
- bearerFormat: Opaque
  description: Opaque service token created via `/api/v1/service-users/{service_user_id}/tokens`.
  name: serviceTokenAuth
  scheme: bearer
  sources:
  - openapi/mocklet-io-openapi.yml
  type: http
- bearerFormat: Opaque
  description: Shared internal secret (`MOCKLET_MCP_INTERNAL_TOKEN`) of the MCP server. Internal listener only.
  name: internalTokenAuth
  scheme: bearer
  sources:
  - openapi/mocklet-io-openapi.yml
  type: http
- bearerFormat: Opaque
  description: Read-only workspace runner token (`mrt_` prefix) created via `/api/v1/workspaces/{workspace_id}/runner-tokens`.
  name: runnerTokenAuth
  scheme: bearer
  sources:
  - openapi/mocklet-io-openapi.yml
  type: http
- bearerFormat: Opaque
  description: Token of one mock started from a share link (`mrun_` prefix), returned by `/api/v1/shares/{share_id}/spawn`.
  name: runTokenAuth
  scheme: bearer
  sources:
  - openapi/mocklet-io-openapi.yml
  type: http
- description: RapidAPI Hub subscription key; RapidAPI forwards with your RapidAPI user name and Mocklet creates a separate account for it.
  header: X-RapidAPI-Key
  in: header
  name: rapidApiKey
  sources:
  - https://docs.mocklet.io/integrations/rapidapi.md
  type: apiKey
- description: OAuth 2.1 for AI clients of the remote MCP server only (authorization server https://auth.mocklet.io, RFC 9207 iss parameter, client ID metadata documents). Access token 1 hour; refresh token mor_ prefix, 30 days after last use.
  flows:
    authorizationCode:
      authorizationUrl: https://auth.mocklet.io/oauth/authorize
      scopes:
        mocklet:read: read-only tools
        mocklet:write: all other tools
        offline_access: issue a refresh token
  name: mcpOAuth
  sources:
  - https://docs.mocklet.io/reference/api/auth.md
  - https://auth.mocklet.io/.well-known/oauth-authorization-server
  type: oauth2
slug: mocklet-io-authentication
source_filename: mocklet-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Mocklet authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.mocklet.io/reference/api/auth.md\ndocs: https://docs.mocklet.io/reference/api/auth\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\ntoken_prefixes:\n  service_token: mst_<id>_<secret>\n  runner_token: mrt_\n  share_run_token: mrun_\n  oauth_refresh_token: mor_\n  oauth_access_token: eyJ… (JWT)\nschemes:\n- name: userJwtAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT bearer token returned by `/api/v1/auth/login`.\n  sources:\n  - openapi/mocklet-io-openapi.yml\n- name: serviceTokenAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Opaque\n  description: Opaque service token created via `/api/v1/service-users/{service_user_id}/tokens`.\n  sources:\n  - openapi/mocklet-io-openapi.yml\n- name: internalTokenAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Opaque\n  description: Shared internal secret (`MOCKLET_MCP_INTERNAL_TOKEN`) of the MCP server.\
  \ Internal listener only.\n  sources:\n  - openapi/mocklet-io-openapi.yml\n- name: runnerTokenAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Opaque\n  description: Read-only workspace runner token (`mrt_` prefix) created via `/api/v1/workspaces/{workspace_id}/runner-tokens`.\n  sources:\n  - openapi/mocklet-io-openapi.yml\n- name: runTokenAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Opaque\n  description: Token of one mock started from a share link (`mrun_` prefix), returned by `/api/v1/shares/{share_id}/spawn`.\n  sources:\n  - openapi/mocklet-io-openapi.yml\n- name: rapidApiKey\n  type: apiKey\n  in: header\n  header: X-RapidAPI-Key\n  description: RapidAPI Hub subscription key; RapidAPI forwards with your RapidAPI user name and Mocklet creates a separate account for it.\n  sources:\n  - https://docs.mocklet.io/integrations/rapidapi.md\n- name: mcpOAuth\n  type: oauth2\n  description: OAuth 2.1 for AI clients of the remote MCP server only (authorization server https://auth.mocklet.io,\
  \ RFC 9207 iss parameter, client ID metadata documents). Access token 1 hour; refresh token mor_ prefix, 30 days after last use.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://auth.mocklet.io/oauth/authorize\n      scopes:\n        mocklet:read: read-only tools\n        mocklet:write: all other tools\n        offline_access: issue a refresh token\n  sources:\n  - https://docs.mocklet.io/reference/api/auth.md\n  - https://auth.mocklet.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/mocklet-io/authentication/mocklet-io-authentication.yml
summary_line: http/apiKey/oauth2 · 7 schemes
tags:
- Company
- API Mocking
- Mock Servers
- HAR
- Testing
- API Contracts
- MCP
- Developer Tools
- Self-Hosted
---
