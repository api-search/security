---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: drumbeats-io-incidents-api-openapi.yml
  format: yaml
  label: Drumbeats.io Incidents API
  slug: drumbeats-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-incidents-api-openapi.yml
- filename: drumbeats-io-monitors-api-openapi.yml
  format: yaml
  label: Drumbeats.io Monitors API
  slug: drumbeats-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-monitors-api-openapi.yml
- filename: drumbeats-io-notification-channels-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Channels API
  slug: drumbeats-io-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-channels-api-openapi.yml
- filename: drumbeats-io-notification-groups-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Groups API
  slug: drumbeats-io-notification-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-groups-api-openapi.yml
- filename: drumbeats-io-ping-api-openapi.yml
  format: yaml
  label: Drumbeats.io Ping API
  slug: drumbeats-io-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-ping-api-openapi.yml
- filename: drumbeats-io-projects-api-openapi.yml
  format: yaml
  label: Drumbeats.io Projects API
  slug: drumbeats-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-projects-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Drumbeats.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Drumbeats.io secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Drumbeats.io
provider_slug: drumbeats-io
scheme_count: 3
schemes:
- bearerFormat: JWT
  description: Enter your JWT token from ID service
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/drumbeats-io-openapi.yml
  type: http
- description: Project-scoped API key (prefix dk_).
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/drumbeats-io-openapi.yml
  type: apiKey
- authorization_url: https://drumbeats.io/oauth/authorize
  description: Hosted MCP server (https://api.drumbeats.io/mcp) is an OAuth 2.1 resource server; authorization code with PKCE S256 and dynamic client registration.
  name: mcpOAuth
  scopes:
  - read
  - manage_monitors
  - manage_projects
  sources:
  - https://api.drumbeats.io/.well-known/oauth-authorization-server
  - https://api.drumbeats.io/.well-known/oauth-protected-resource/mcp
  token_url: https://api.drumbeats.io/id/v1/oauth/token
  type: oauth2
slug: drumbeats-io-authentication
source_filename: drumbeats-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/drumbeats-io-openapi.yml\n- https://drumbeats.io/docs/rest-api\n- https://drumbeats.io/connect\n- https://api.drumbeats.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Enter your JWT token from ID service\n  sources:\n  - openapi/drumbeats-io-openapi.yml\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Project-scoped API key (prefix dk_).\n  sources:\n  - openapi/drumbeats-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  description: Hosted MCP server (https://api.drumbeats.io/mcp) is an OAuth 2.1 resource server; authorization code with PKCE S256 and dynamic client registration.\n  authorization_url: https://drumbeats.io/oauth/authorize\n  token_url: https://api.drumbeats.io/id/v1/oauth/token\n  scopes:\n\
  \  - read\n  - manage_monitors\n  - manage_projects\n  sources:\n  - https://api.drumbeats.io/.well-known/oauth-authorization-server\n  - https://api.drumbeats.io/.well-known/oauth-protected-resource/mcp\ndocs: https://drumbeats.io/docs/rest-api#choose-a-key-type\nnotes:\n- Ping API (/v1/ping, /v1/s-ping) takes no authentication; the monitor UUID in the URL is the credential and cannot be rotated.\n- 'API keys: project-scoped or account-scoped, format dk_<env>_<26-char-random>, expire 1 to 365 days, max 3 active per user per type; pass in X-API-Key\n  or Authorization: Bearer {apiKey}.'\n- 'Dashboard sign-in: email and password with optional TOTP two-factor, which a project can require.'\n"
source_yaml_url: https://artifacts.apis.io/drumbeats-io/authentication/drumbeats-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Monitoring
- Cron Jobs
- Heartbeat Monitoring
- Uptime Monitoring
- Incident Management
- Alerting
- MCP
- DevOps
---
