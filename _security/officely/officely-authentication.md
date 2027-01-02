---
anonymous_access: false
api_key_in: []
api_specs:
- filename: officely-directory-api-openapi.yml
  format: yaml
  label: Officely Directory API
  slug: officely-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-directory-api-openapi.yml
- filename: officely-insights-api-openapi.yml
  format: yaml
  label: Officely Insights API
  slug: officely-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-insights-api-openapi.yml
- filename: officely-offices-api-openapi.yml
  format: yaml
  label: Officely Offices API
  slug: officely-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-offices-api-openapi.yml
- filename: officely-work-statuses-api-openapi.yml
  format: yaml
  label: Officely Work statuses API
  slug: officely-work-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-work-statuses-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Officely Authentication
name_suffix: Authentication
oauth_flows: []
overview: Officely secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Officely
provider_slug: officely
scheme_count: 3
schemes:
- api: Officely HTTP API (api.officely.app) and MCP server
  description: 'Account API Token sent as Authorization: Bearer <token>. Created with account_api_token.create; the value is returned only once; grants list its permissions; optional fixed expiry; revoked under Account settings → Developers.'
  name: accountApiToken
  scheme: bearer
  sources:
  - https://docs.officely.app/reference/http-api
  token_prefix: oat_v1_
  type: http
- api: Officely MCP server (mcp.officely.app) and HTTP API
  description: People connecting an MCP client sign in with OAuth and the agent acts with their role.
  dynamic_client_registration: https://officely.app/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://officely.app/oauth/authorize
      pkce: S256
      scopes:
      - officely
      - offline_access
      tokenUrl: https://officely.app/oauth/token
  name: oauth
  sources:
  - https://officely.app/.well-known/oauth-authorization-server
  type: oauth2
- api: Officely Reporting API (api.getofficely.com)
  description: Workspace-owned API token with workspace-wide reporting access. The workspace is derived from the verified token. Office, team, and person filters narrow results; they are not delegated authorization scopes.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/officely-reporting-api-openapi.yml
  type: http
slug: officely-authentication
source_filename: officely-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.officely.app/reference/authentication\n- https://docs.officely.app/building/authentication\n- https://docs.officely.app/reference/http-api\n- openapi/officely-reporting-api-openapi.yml\n- https://officely.app/.well-known/oauth-authorization-server\ndocs: https://docs.officely.app/reference/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: accountApiToken\n  type: http\n  scheme: bearer\n  api: Officely HTTP API (api.officely.app) and MCP server\n  token_prefix: oat_v1_\n  description: 'Account API Token sent as Authorization: Bearer <token>. Created with account_api_token.create; the value is returned only once; grants list its permissions; optional fixed expiry; revoked under Account settings → Developers.'\n  sources:\n  - https://docs.officely.app/reference/http-api\n- name: oauth\n  type: oauth2\n  api: Officely MCP server (mcp.officely.app) and HTTP API\n  flows:\n    authorizationCode:\n\
  \      authorizationUrl: https://officely.app/oauth/authorize\n      tokenUrl: https://officely.app/oauth/token\n      pkce: S256\n      scopes:\n      - officely\n      - offline_access\n  dynamic_client_registration: https://officely.app/oauth/register\n  description: People connecting an MCP client sign in with OAuth and the agent acts with their role.\n  sources:\n  - https://officely.app/.well-known/oauth-authorization-server\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  api: Officely Reporting API (api.getofficely.com)\n  description: Workspace-owned API token with workspace-wide reporting access. The workspace is derived from the verified token. Office, team, and person filters narrow results; they are not delegated authorization scopes.\n  sources:\n  - openapi/officely-reporting-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/officely/authentication/officely-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Workplace Management
- Desk Booking
- Room Booking
- Hybrid Work
- Facilities
- MCP
- Webhook
---
