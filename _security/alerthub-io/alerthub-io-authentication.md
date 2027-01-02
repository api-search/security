---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: alerthub-io-event-api-openapi.yml
  format: yaml
  label: AlertHub Event API
  slug: alerthub-io-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-event-api-openapi.yml
- filename: alerthub-io-profiles-api-openapi.yml
  format: yaml
  label: AlertHub Profiles API
  slug: alerthub-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-profiles-api-openapi.yml
- filename: alerthub-io-schedule-api-openapi.yml
  format: yaml
  label: AlertHub Schedule API
  slug: alerthub-io-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-schedule-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AlertHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: AlertHub secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AlertHub
provider_slug: alerthub-io
scheme_count: 2
schemes:
- applies_to: REST API https://alerthub.io/api
  in: header
  name: ApiKeyAuth
  note: Key generated under Profile > API Keys; shown once; revocable in the dashboard.
  parameter: X-API-KEY
  sources:
  - openapi/alerthub-io-openapi.yml
  type: apiKey
- applies_to: hosted MCP server https://alerthub.io/mcp
  dynamic_client_registration: https://alerthub.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://alerthub.io/oauth/authorize
      refreshUrl: https://alerthub.io/api/oauth/token
      scopes:
      - alerts:read
      - alerts:write
      - schedules:write
      - profiles:read
      tokenUrl: https://alerthub.io/api/oauth/token
  name: MCP OAuth 2.1
  pkce: S256
  revocation: https://alerthub.io/api/oauth/revoke
  sources:
  - https://alerthub.io/.well-known/oauth-authorization-server
  - https://alerthub.io/docs
  token_endpoint_auth_methods:
  - none
  token_format: RS256 Bearer JWT, aud https://alerthub.io/mcp (RFC 8707)
  type: oauth2
slug: alerthub-io-authentication
source_filename: alerthub-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/alerthub-io-openapi.yml; https://alerthub.io/docs; https://alerthub.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/alerthub-io-openapi.yml\n  applies_to: REST API https://alerthub.io/api\n  note: Key generated under Profile > API Keys; shown once; revocable in the dashboard.\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: hosted MCP server https://alerthub.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://alerthub.io/oauth/authorize\n      tokenUrl: https://alerthub.io/api/oauth/token\n      refreshUrl: https://alerthub.io/api/oauth/token\n      scopes:\n      - alerts:read\n      - alerts:write\n      - schedules:write\n      - profiles:read\n  pkce: S256\n  dynamic_client_registration: https://alerthub.io/api/oauth/register\n\
  \  revocation: https://alerthub.io/api/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  token_format: RS256 Bearer JWT, aud https://alerthub.io/mcp (RFC 8707)\n  sources:\n  - https://alerthub.io/.well-known/oauth-authorization-server\n  - https://alerthub.io/docs\ndocs: https://alerthub.io/docs\n"
source_yaml_url: https://artifacts.apis.io/alerthub-io/authentication/alerthub-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Alerting
- Notification
- DevOps
- Monitoring
- Webhook
- MCP
- Scheduling
---
