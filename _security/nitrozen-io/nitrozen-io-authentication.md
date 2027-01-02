---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nitrozen-io-authentication-api-openapi.yml
  format: yaml
  label: Nitrozen Authentication API
  slug: nitrozen-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-authentication-api-openapi.yml
- filename: nitrozen-io-entries-api-openapi.yml
  format: yaml
  label: Nitrozen Entries API
  slug: nitrozen-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-entries-api-openapi.yml
- filename: nitrozen-io-projects-api-openapi.yml
  format: yaml
  label: Nitrozen Projects API
  slug: nitrozen-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-projects-api-openapi.yml
- filename: nitrozen-io-public-api-openapi.yml
  format: yaml
  label: Nitrozen Public API
  slug: nitrozen-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-public-api-openapi.yml
- filename: nitrozen-io-users-api-openapi.yml
  format: yaml
  label: Nitrozen Users API
  slug: nitrozen-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-users-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nitrozen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nitrozen secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Nitrozen
provider_slug: nitrozen-io
scheme_count: 2
schemes:
- description: 'API token created by the user at https://nitrozen.io/api-tokens and sent as Authorization: Bearer <token>. Dashboard API tokens do not expire and can be revoked by the user. Recommended for agents per auth.md.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/nitrozen-io-openapi.yml
  - https://nitrozen.io/auth.md
  type: http
- flows:
    authorizationCode:
      authorizationUrl: https://nitrozen.io/oauth/authorize
      pkce: S256 required
      scopes:
        read: read your account, usage, projects and changelog entries
        tokens: list, create and revoke API tokens
        write: create, update and delete projects and changelog entries (includes read)
      tokenUrl: https://nitrozen.io/oauth/token
  metadata:
  - https://nitrozen.io/.well-known/oauth-authorization-server
  - https://nitrozen.io/.well-known/oauth-protected-resource
  - https://mcp.nitrozen.io/.well-known/oauth-protected-resource
  name: OAuth2
  registration:
    clients: public only (token_endpoint_auth_method none)
    endpoint: https://nitrozen.io/oauth/register
    note: Documented in auth.md; not called by this pipeline.
    standard: RFC 7591
  sources:
  - https://nitrozen.io/auth.md
  - https://nitrozen.io/.well-known/oauth-authorization-server
  token_lifetimes:
    access_token: 1 hour
    refresh_token: 60 days, rotating
  type: oauth2
slug: nitrozen-io-authentication
source_filename: nitrozen-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nitrozen.io/auth.md\ndocs: https://nitrozen.io/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\n  note: 'The OpenAPI declares only BearerAuth; auth.md and the OAuth metadata documents add OAuth 2.0 authorization code + PKCE (S256)\n    with dynamic client registration. Both credentials are sent as Authorization: Bearer.'\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API token created by the user at https://nitrozen.io/api-tokens and sent as Authorization: Bearer <token>. Dashboard\n    API tokens do not expire and can be revoked by the user. Recommended for agents per auth.md.'\n  sources:\n  - openapi/nitrozen-io-openapi.yml\n  - https://nitrozen.io/auth.md\n- name: OAuth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://nitrozen.io/oauth/authorize\n      tokenUrl: https://nitrozen.io/oauth/token\n      pkce: S256 required\n      scopes:\n       \
  \ read: read your account, usage, projects and changelog entries\n        write: create, update and delete projects and changelog entries (includes read)\n        tokens: list, create and revoke API tokens\n  registration:\n    endpoint: https://nitrozen.io/oauth/register\n    standard: RFC 7591\n    clients: public only (token_endpoint_auth_method none)\n    note: Documented in auth.md; not called by this pipeline.\n  token_lifetimes:\n    access_token: 1 hour\n    refresh_token: 60 days, rotating\n  metadata:\n  - https://nitrozen.io/.well-known/oauth-authorization-server\n  - https://nitrozen.io/.well-known/oauth-protected-resource\n  - https://mcp.nitrozen.io/.well-known/oauth-protected-resource\n  sources:\n  - https://nitrozen.io/auth.md\n  - https://nitrozen.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/nitrozen-io/authentication/nitrozen-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Widgets
---
