---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pressplover-accounts-api-openapi.yml
  format: yaml
  label: Pressplover Accounts API
  slug: pressplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-accounts-api-openapi.yml
- filename: pressplover-discovery-api-openapi.yml
  format: yaml
  label: Pressplover Discovery API
  slug: pressplover-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-discovery-api-openapi.yml
- filename: pressplover-oauth-api-openapi.yml
  format: yaml
  label: Pressplover OAuth API
  slug: pressplover-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-oauth-api-openapi.yml
- filename: pressplover-posts-api-openapi.yml
  format: yaml
  label: Pressplover Posts API
  slug: pressplover-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-posts-api-openapi.yml
- filename: pressplover-webhooks-api-openapi.yml
  format: yaml
  label: Pressplover Webhooks API
  slug: pressplover-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pressplover Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Pressplover secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Pressplover
provider_slug: pressplover
scheme_count: 2
schemes:
- description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/pressplover-openapi.yml
  type: http
- description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'
  flows:
  - authorizationUrl: https://pressplover.com/v1/oauth/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://pressplover.com/v1/oauth/token
  name: oauth2
  sources:
  - openapi/pressplover-openapi.yml
  type: oauth2
slug: pressplover-authentication
source_filename: pressplover-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://pressplover.com/developers/#oauth\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'API key from POST /v1/accounts. Not scoped: full access to its account.'\n  sources:\n  - openapi/pressplover-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://pressplover.com/v1/oauth/authorize\n    tokenUrl: https://pressplover.com/v1/oauth/token\n    scopes: 5\n  description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591,\n    opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens\n    work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access\n    token as Authorization: Bearer.'\n\
  \  sources:\n  - openapi/pressplover-openapi.yml\ndocs: https://pressplover.com/developers/#oauth\ndiscovery:\n  authorization_server_metadata: https://pressplover.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://pressplover.com/.well-known/oauth-protected-resource/mcp\n  issuer: https://pressplover.com\napi_key:\n  obtained_from: POST /v1/accounts (shown once)\n  prefix: ak_\n  scoped: false\n  header: 'Authorization: Bearer'\noauth:\n  version: OAuth 2.1\n  pkce: S256 only\n  dynamic_client_registration: POST /v1/oauth/register (RFC 7591; public clients, https or loopback redirect URIs)\n  access_token: opaque, at_ prefix, one hour\n  refresh_token: 30 days, rotated on every use\n  revocation: POST /v1/oauth/revoke\n  consent: 'An agent cannot approve for you: approving needs the link from your inbox.'\n  insufficient_scope: 403 with error=\"insufficient_scope\"\nnote: The oauth2 scheme description in openapi.yml says \"the URLs below are yawplet.com's\"\
  , but the URLs in pressplover's\n  file are pressplover.com's; the docs say each site is its own issuer.\n"
source_yaml_url: https://artifacts.apis.io/pressplover/authentication/pressplover-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Press Releases
- News
- AI Agents
- MCP
- Content Moderation
- User Generated Content
---
