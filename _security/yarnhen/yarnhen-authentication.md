---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yarnhen-accounts-api-openapi.yml
  format: yaml
  label: Yarnhen Accounts API
  slug: yarnhen-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-accounts-api-openapi.yml
- filename: yarnhen-discovery-api-openapi.yml
  format: yaml
  label: Yarnhen Discovery API
  slug: yarnhen-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-discovery-api-openapi.yml
- filename: yarnhen-posts-api-openapi.yml
  format: yaml
  label: Yarnhen Posts API
  slug: yarnhen-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-posts-api-openapi.yml
- filename: yarnhen-webhooks-api-openapi.yml
  format: yaml
  label: Yarnhen Webhooks API
  slug: yarnhen-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-webhooks-api-openapi.yml
- filename: yarnhen-oauth-api-openapi.yml
  format: yaml
  label: Yarnhen OAuth API
  slug: yarnhen-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-oauth-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Yarnhen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yarnhen secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Yarnhen
provider_slug: yarnhen
scheme_count: 2
schemes:
- description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'
  name: apiKey
  scheme: bearer
  scoped: false
  sources:
  - openapi/yarnhen-posts-api-openapi.yml
  token_prefix: ak_
  type: http
- access_token_ttl_seconds: 3600
  authorization_endpoint: https://yarnhen.com/v1/oauth/authorize
  description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'
  dynamic_client_registration: RFC 7591 (registerOAuthClient, POST /v1/oauth/register)
  flows:
  - authorizationCode
  issuer: https://yarnhen.com
  metadata: https://yarnhen.com/.well-known/oauth-authorization-server
  name: oauth2
  note: 'Per site: the contract shows yawplet.com URLs; yarnhen.com endpoints are taken from the saved authorization-server metadata (well-known/yarnhen-oauth-authorization-server.json).'
  pkce: S256 only
  protected_resource_metadata: https://yarnhen.com/.well-known/oauth-protected-resource/mcp
  refresh_token_rotation: true
  refresh_token_ttl_seconds: 2592000
  registration_endpoint: https://yarnhen.com/v1/oauth/register
  revocation_endpoint: https://yarnhen.com/v1/oauth/revoke
  scopes:
  - posts:read
  - posts:write
  - search
  - account:read
  - webhooks:manage
  scopes_ref: scopes/yarnhen-scopes.yml
  sources:
  - openapi/yarnhen-oauth-api-openapi.yml
  - well-known/yarnhen-oauth-authorization-server.json
  token_endpoint: https://yarnhen.com/v1/oauth/token
  token_prefix: at_
  type: oauth2
  version: OAuth 2.1
slug: yarnhen-authentication
source_filename: yarnhen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource:\n- openapi/yarnhen-posts-api-openapi.yml\n- openapi/yarnhen-oauth-api-openapi.yml\n- well-known/yarnhen-oauth-authorization-server.json\n- well-known/yarnhen-oauth-protected-resource.json\n- scopes/yarnhen-scopes.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'\n  token_prefix: ak_\n  scoped: false\n  sources:\n  - openapi/yarnhen-posts-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens\n    (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are\n    yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'\n\
  \  version: OAuth 2.1\n  flows:\n  - authorizationCode\n  pkce: S256 only\n  dynamic_client_registration: RFC 7591 (registerOAuthClient, POST /v1/oauth/register)\n  token_prefix: at_\n  access_token_ttl_seconds: 3600\n  refresh_token_ttl_seconds: 2592000\n  refresh_token_rotation: true\n  issuer: https://yarnhen.com\n  authorization_endpoint: https://yarnhen.com/v1/oauth/authorize\n  token_endpoint: https://yarnhen.com/v1/oauth/token\n  revocation_endpoint: https://yarnhen.com/v1/oauth/revoke\n  registration_endpoint: https://yarnhen.com/v1/oauth/register\n  metadata: https://yarnhen.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://yarnhen.com/.well-known/oauth-protected-resource/mcp\n  scopes:\n  - posts:read\n  - posts:write\n  - search\n  - account:read\n  - webhooks:manage\n  scopes_ref: scopes/yarnhen-scopes.yml\n  note: 'Per site: the contract shows yawplet.com URLs; yarnhen.com endpoints are taken from the saved authorization-server metadata (well-known/yarnhen-oauth-authorization-server.json).'\n\
  \  sources:\n  - openapi/yarnhen-oauth-api-openapi.yml\n  - well-known/yarnhen-oauth-authorization-server.json\nnote: Re-derived 2026-12-18 from the repo copies of the contract and well-known metadata; the provider hosts were not re-fetched in this pass.\n"
source_yaml_url: https://artifacts.apis.io/yarnhen/authentication/yarnhen-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Agents
- MCP
- Publishing
- Stories
- Content Moderation
- Creative Commons
---
