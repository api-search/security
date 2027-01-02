---
anonymous_access: false
api_key_in: []
api_specs:
- filename: render-st-account-api-openapi.yml
  format: yaml
  label: RenderStreet Account API
  slug: render-st-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-account-api-openapi.yml
- filename: render-st-engines-api-openapi.yml
  format: yaml
  label: RenderStreet Engines API
  slug: render-st-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-engines-api-openapi.yml
- filename: render-st-files-api-openapi.yml
  format: yaml
  label: RenderStreet Files API
  slug: render-st-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-files-api-openapi.yml
- filename: render-st-jobs-api-openapi.yml
  format: yaml
  label: RenderStreet Jobs API
  slug: render-st-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-jobs-api-openapi.yml
- filename: render-st-oauth-api-openapi.yml
  format: yaml
  label: RenderStreet OAuth API
  slug: render-st-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-oauth-api-openapi.yml
- filename: render-st-service-api-openapi.yml
  format: yaml
  label: RenderStreet Service API
  slug: render-st-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-service-api-openapi.yml
- filename: render-st-webhooks-api-openapi.yml
  format: yaml
  label: RenderStreet Webhooks API
  slug: render-st-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/render-st/openapi/render-st-webhooks-api-openapi.yml
auth_types: []
description: 'RenderStreet API v2 accepts two authentication styles - scoped API keys from the dashboard (Bearer token, `rs_live_` prefix) for an integrator''s own account, and OAuth 2.1 Authorization Code + PKCE (S256-only) for apps that act on other people''s accounts. Both are sent as `Authorization: Bearer ...`; the access token issued through OAuth uses the `rs_at_` prefix. Keys sent in a URL are refused and treated as leaked. OAuth server metadata is published at `/.well-known/oauth-authorization-server`.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RenderStreet Authentication
name_suffix: Authentication
oauth_flows: []
overview: RenderStreet declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RenderStreet
provider_slug: render-st
scheme_count: 2
schemes:
- bearerFormat: rs_live_…
  description: 'An API key from the dashboard (my.render.st, My account → API keys), sent as `Authorization: Bearer rs_live_...`. Keys are created and revoked in the dashboard only, never through the API; a key is shown once. Up to 20 active keys per account, each with a name, scopes and an optional expiry date. A revoked key stops working within 60 seconds and the FTP logins it issued are revoked with it.'
  ip_allow_list: true
  name: ApiKey
  prefix: rs_live_
  scheme: bearer
  scope_detail: scopes/render-st-scopes.yml
  source: openapi/render-st-openapi.yml
  sub_accounts: a sub-account's key sees only that sub-account's jobs
  type: http
- access_token_prefix: rs_at_
  access_token_ttl_seconds: 3600
  authorizationUrl: https://api.render.st/v2/oauth/authorize
  client_metadata_document: Published over HTTPS (JSON, <=10 KB); the URL is the `client_id` and must repeat the URL as `client_id` in the body, with `client_name` and `redirect_uris`. `token_endpoint_auth_method` `none`.
  description: OAuth 2.1 Authorization Code with PKCE (S256-only) for third-party apps that act on other people's RenderStreet accounts. The issued access token (`rs_at_...`) works for one hour and is sent like an API key. Refresh tokens are single-use. A connection ends after 90 days without a refresh.
  dynamic_client_registration: true (RFC 7591)
  flow: authorizationCode
  idle_connection_timeout_days: 90
  name: OAuth
  pkce: required (S256 only)
  redirect_uri_schemes:
  - https
  - http on 127.0.0.1 or localhost (any port)
  - custom (e.g. com.example.app:/callback)
  refreshUrl: https://api.render.st/v2/oauth/token
  refresh_token_prefix: rs_rt_
  registrationUrl: https://api.render.st/v2/oauth/register
  resource_indicators:
  - https://api.render.st/v2
  - https://api.render.st/mcp
  resource_note: A token issued for one resource does not work on the other. The MCP server at https://api.render.st/mcp is an OAuth 2.0 protected resource; `tools/list` needs no login, but calling a tool without a login returns 401 with `WWW-Authenticate` pointing at the sign-in.
  revocationUrl: https://api.render.st/v2/oauth/revoke
  scope_detail: scopes/render-st-scopes.yml
  server_metadata_url: https://api.render.st/.well-known/oauth-authorization-server
  source: openapi/render-st-openapi.yml
  tokenUrl: https://api.render.st/v2/oauth/token
  type: oauth2
slug: render-st-authentication
source_filename: render-st-authentication.yml
source_heading: Authentication Profile
source_url: https://render.st/api/v2/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://render.st/api/v2/\ndocs: https://render.st/api/v2/\nsources:\n- https://render.st/api/v2/\n- https://render.st/api/v2/llms.txt\n- https://api.render.st/v2/openapi.json\ndescription: >-\n  RenderStreet API v2 accepts two authentication styles - scoped API keys from\n  the dashboard (Bearer token, `rs_live_` prefix) for an integrator's own\n  account, and OAuth 2.1 Authorization Code + PKCE (S256-only) for apps that\n  act on other people's accounts. Both are sent as `Authorization: Bearer ...`;\n  the access token issued through OAuth uses the `rs_at_` prefix. Keys sent\n  in a URL are refused and treated as leaked. OAuth server metadata is\n  published at `/.well-known/oauth-authorization-server`.\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: rs_live_…\n  description: >-\n    An API key from the dashboard (my.render.st, My account → API keys),\n    sent as `Authorization: Bearer rs_live_...`.\
  \ Keys are created and\n    revoked in the dashboard only, never through the API; a key is shown\n    once. Up to 20 active keys per account, each with a name, scopes and\n    an optional expiry date. A revoked key stops working within 60 seconds\n    and the FTP logins it issued are revoked with it.\n  prefix: rs_live_\n  scope_detail: scopes/render-st-scopes.yml\n  ip_allow_list: true\n  sub_accounts: a sub-account's key sees only that sub-account's jobs\n  source: openapi/render-st-openapi.yml\n- name: OAuth\n  type: oauth2\n  description: >-\n    OAuth 2.1 Authorization Code with PKCE (S256-only) for third-party\n    apps that act on other people's RenderStreet accounts. The issued\n    access token (`rs_at_...`) works for one hour and is sent like an API\n    key. Refresh tokens are single-use. A connection ends after 90 days\n    without a refresh.\n  flow: authorizationCode\n  pkce: required (S256 only)\n  authorizationUrl: https://api.render.st/v2/oauth/authorize\n  tokenUrl: https://api.render.st/v2/oauth/token\n\
  \  refreshUrl: https://api.render.st/v2/oauth/token\n  revocationUrl: https://api.render.st/v2/oauth/revoke\n  registrationUrl: https://api.render.st/v2/oauth/register\n  server_metadata_url: https://api.render.st/.well-known/oauth-authorization-server\n  dynamic_client_registration: true (RFC 7591)\n  client_metadata_document: >-\n    Published over HTTPS (JSON, <=10 KB); the URL is the `client_id` and\n    must repeat the URL as `client_id` in the body, with `client_name` and\n    `redirect_uris`. `token_endpoint_auth_method` `none`.\n  resource_indicators:\n  - https://api.render.st/v2\n  - https://api.render.st/mcp\n  resource_note: >-\n    A token issued for one resource does not work on the other. The MCP\n    server at https://api.render.st/mcp is an OAuth 2.0 protected\n    resource; `tools/list` needs no login, but calling a tool without a\n    login returns 401 with `WWW-Authenticate` pointing at the sign-in.\n  access_token_prefix: rs_at_\n  refresh_token_prefix: rs_rt_\n  access_token_ttl_seconds:\
  \ 3600\n  idle_connection_timeout_days: 90\n  redirect_uri_schemes:\n  - https\n  - http on 127.0.0.1 or localhost (any port)\n  - custom (e.g. com.example.app:/callback)\n  scope_detail: scopes/render-st-scopes.yml\n  source: openapi/render-st-openapi.yml\nnotes:\n- Every request except `/v2/health`, `/v2/` and `/v2/openapi.json` needs a Bearer token.\n- Keys sent in a URL are refused and must be treated as leaked.\n- Repeated authentication failures block the IP for 15 minutes (see rate-limits/).\n- The account owner is emailed when a key is created or revoked.\n"
source_yaml_url: https://artifacts.apis.io/render-st/authentication/render-st-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Render Farm
- Rendering
- Blender
- Modo
- Cloud Rendering
- GPU
- 3D Graphics
- Animation
- Visual Effects
---
