---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: pndr-io-activity-api-openapi.yml
  format: yaml
  label: Pndr Activity API
  slug: pndr-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-activity-api-openapi.yml
- filename: pndr-io-attachments-api-openapi.yml
  format: yaml
  label: Pndr Attachments API
  slug: pndr-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-attachments-api-openapi.yml
- filename: pndr-io-bots-api-openapi.yml
  format: yaml
  label: Pndr Bots API
  slug: pndr-io-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-bots-api-openapi.yml
- filename: pndr-io-calendar-api-openapi.yml
  format: yaml
  label: Pndr Calendar API
  slug: pndr-io-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-calendar-api-openapi.yml
- filename: pndr-io-checklist-api-openapi.yml
  format: yaml
  label: Pndr Checklist API
  slug: pndr-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-checklist-api-openapi.yml
- filename: pndr-io-comments-api-openapi.yml
  format: yaml
  label: Pndr Comments API
  slug: pndr-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-comments-api-openapi.yml
- filename: pndr-io-dashboard-api-openapi.yml
  format: yaml
  label: Pndr Dashboard API
  slug: pndr-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-dashboard-api-openapi.yml
- filename: pndr-io-habits-api-openapi.yml
  format: yaml
  label: Pndr Habits API
  slug: pndr-io-habits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-habits-api-openapi.yml
- filename: pndr-io-ideas-api-openapi.yml
  format: yaml
  label: Pndr Ideas API
  slug: pndr-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-ideas-api-openapi.yml
- filename: pndr-io-logs-api-openapi.yml
  format: yaml
  label: Pndr Logs API
  slug: pndr-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-logs-api-openapi.yml
- filename: pndr-io-packages-api-openapi.yml
  format: yaml
  label: Pndr Packages API
  slug: pndr-io-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-packages-api-openapi.yml
- filename: pndr-io-search-api-openapi.yml
  format: yaml
  label: Pndr Search API
  slug: pndr-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-search-api-openapi.yml
- filename: pndr-io-settings-api-openapi.yml
  format: yaml
  label: Pndr Settings API
  slug: pndr-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-settings-api-openapi.yml
- filename: pndr-io-sports-api-openapi.yml
  format: yaml
  label: Pndr Sports API
  slug: pndr-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-sports-api-openapi.yml
- filename: pndr-io-tags-api-openapi.yml
  format: yaml
  label: Pndr Tags API
  slug: pndr-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-tags-api-openapi.yml
- filename: pndr-io-thoughts-api-openapi.yml
  format: yaml
  label: Pndr Thoughts API
  slug: pndr-io-thoughts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-thoughts-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pndr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pndr secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pndr
provider_slug: pndr-io
scheme_count: 3
schemes:
- description: API client secret, client credentials JWT or OAuth token. An API client needs the scope of the matching MCP tool, or * where there is none (403 otherwise). No token can use /encryption, /oauth-clients, /oauth-connections or /calendar.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/pndr-io-openapi.yml
  type: http
- description: Session cookie from Google OAuth login
  in: cookie
  name: SessionAuth
  parameter: connect.sid
  sources:
  - openapi/pndr-io-openapi.yml
  type: apiKey
- authorization_endpoint: https://pndr.io/oauth/authorize
  description: 'Documented on https://pndr.io/docs: one-click OAuth with Dynamic Client Registration (RFC 7591) for Claude; access tokens renew hourly; a connection lapses after 90 days without use. Bearer-token mode uses an API client secret created in Settings -> API Clients (token expiration 1 hour by default, at most 1 year; the secret itself never expires).'
  dynamic_client_registration: true
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  - client_credentials
  metadata: https://pndr.io/.well-known/oauth-authorization-server
  name: OAuth2 (MCP and API clients)
  registration_endpoint: https://pndr.io/oauth/register
  sources:
  - https://pndr.io/docs
  - https://pndr.io/llms.txt
  token_endpoint: https://pndr.io/oauth/token
  type: oauth2
slug: pndr-io-authentication
source_filename: pndr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://pndr.io/docs\n- https://pndr.io/.well-known/oauth-authorization-server\n- openapi/pndr-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API client secret, client credentials JWT or OAuth token. An API client needs the scope of the matching MCP tool, or * where there is none (403 otherwise). No token can use /encryption, /oauth-clients, /oauth-connections or /calendar.\n  sources:\n  - openapi/pndr-io-openapi.yml\n- name: SessionAuth\n  type: apiKey\n  in: cookie\n  parameter: connect.sid\n  description: Session cookie from Google OAuth login\n  sources:\n  - openapi/pndr-io-openapi.yml\n- name: OAuth2 (MCP and API clients)\n  type: oauth2\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  - client_credentials\n  authorization_endpoint: https://pndr.io/oauth/authorize\n  token_endpoint:\
  \ https://pndr.io/oauth/token\n  registration_endpoint: https://pndr.io/oauth/register\n  dynamic_client_registration: true\n  metadata: https://pndr.io/.well-known/oauth-authorization-server\n  description: 'Documented on https://pndr.io/docs: one-click OAuth with Dynamic Client Registration (RFC 7591) for Claude; access tokens renew hourly; a connection lapses after 90 days without use. Bearer-token mode uses an API client secret created in Settings -> API Clients (token expiration 1 hour by default, at most 1 year; the secret itself never expires).'\n  sources:\n  - https://pndr.io/docs\n  - https://pndr.io/llms.txt\ndocs: https://pndr.io/docs\nrestrictions: 'No token can manage API clients, connected apps or your PIN, or read your Google Calendar: that takes a signed-in browser.'\n"
source_yaml_url: https://artifacts.apis.io/pndr-io/authentication/pndr-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Productivity
- Task Management
- Habit Tracking
- Journaling
- MCP
- Personal Information Management
- Calendar
---
