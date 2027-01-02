---
anonymous_access: false
api_key_in: []
api_specs:
- filename: passlet-io-connection-api-openapi.yml
  format: yaml
  label: Passlet Connection API
  slug: passlet-io-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-connection-api-openapi.yml
- filename: passlet-io-passes-api-openapi.yml
  format: yaml
  label: Passlet Passes API
  slug: passlet-io-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-passes-api-openapi.yml
- filename: passlet-io-projects-api-openapi.yml
  format: yaml
  label: Passlet Projects API
  slug: passlet-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-projects-api-openapi.yml
- filename: passlet-io-scans-api-openapi.yml
  format: yaml
  label: Passlet Scans API
  slug: passlet-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-scans-api-openapi.yml
- filename: passlet-io-template-versions-api-openapi.yml
  format: yaml
  label: Passlet Template Versions API
  slug: passlet-io-template-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-template-versions-api-openapi.yml
- filename: passlet-io-templates-api-openapi.yml
  format: yaml
  label: Passlet Templates API
  slug: passlet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-templates-api-openapi.yml
- filename: passlet-io-webhook-events-api-openapi.yml
  format: yaml
  label: Passlet Webhook Events API
  slug: passlet-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhook-events-api-openapi.yml
- filename: passlet-io-webhooks-api-openapi.yml
  format: yaml
  label: Passlet Webhooks API
  slug: passlet-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Passlet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Passlet secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Passlet
provider_slug: passlet-io
scheme_count: 2
schemes:
- alternate_header: X-API-Key
  bearerFormat: plt_<secret>
  description: 'Passlet access token (`plt_*`) sent as `Authorization: Bearer <token>` or `X-API-Key`. Authorized scopes are listed per operation under `x-required-scopes`.'
  errors:
    insufficient_scope: 403 FORBIDDEN
    missing_or_invalid: 401 UNAUTHORIZED
  lifecycle: Tokens are created in the console Access tokens page (owners and members), the secret is shown only once, an optional expiration date can be set (empty = non-expiring) with email expiry reminders 30, 14, 7, 3 and 1 days before expiry.
  name: bearerAuth
  plan_restriction: Access tokens are part of Passlet DevKit; on a Passlet Loyalty plan tokens get 403 FORBIDDEN.
  scheme: bearer
  sources:
  - openapi/passlet-io-openapi.yml
  - https://docs.passlet.io/developers/access-tokens.md
  surface: REST API (https://api.passlet.io)
  token_prefix: plt_
  type: http
  workspace_binding: Tokens belong to exactly one workspace; there is no workspace parameter.
- description: The MCP endpoint answers 401 with `WWW-Authenticate Bearer resource_metadata=...` pointing at an RFC 9728 protected-resource document; clients sign in through the authorization server at https://api.passlet.io/api/auth (authorization code + refresh token, public clients, dynamic client registration).
  flows:
    authorizationCode:
      authorizationUrl: https://api.passlet.io/api/auth/oauth2/authorize
      registrationUrl: https://api.passlet.io/api/auth/oauth2/register
      scopes:
      - openid
      - profile
      - email
      - offline_access
      - templates:read
      - templates:write
      - passes:read
      - passes:write
      tokenUrl: https://api.passlet.io/api/auth/oauth2/token
  name: mcpOAuth
  sources:
  - https://mcp.passlet.io/.well-known/oauth-protected-resource/mcp
  - https://api.passlet.io/api/auth/.well-known/oauth-authorization-server
  surface: MCP server (https://mcp.passlet.io/mcp)
  type: oauth2
slug: passlet-io-authentication
source_filename: passlet-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.passlet.io/developers/access-tokens.md\n- https://docs.passlet.io/api-reference/overview.md\n- https://mcp.passlet.io/.well-known/oauth-protected-resource/mcp\n- https://api.passlet.io/api/auth/.well-known/oauth-authorization-server\ndocs: https://docs.passlet.io/developers/access-tokens\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: plt_<secret>\n  surface: REST API (https://api.passlet.io)\n  description: 'Passlet access token (`plt_*`) sent as `Authorization: Bearer <token>` or `X-API-Key`.\n    Authorized scopes are listed per operation under `x-required-scopes`.'\n  alternate_header: X-API-Key\n  token_prefix: plt_\n  lifecycle: Tokens are created in the console Access tokens page (owners and members), the secret\n    is shown only once, an optional expiration date can be set (empty = non-expiring) with email\n    expiry reminders\
  \ 30, 14, 7, 3 and 1 days before expiry.\n  workspace_binding: Tokens belong to exactly one workspace; there is no workspace parameter.\n  errors:\n    missing_or_invalid: 401 UNAUTHORIZED\n    insufficient_scope: 403 FORBIDDEN\n  plan_restriction: Access tokens are part of Passlet DevKit; on a Passlet Loyalty plan tokens get\n    403 FORBIDDEN.\n  sources:\n  - openapi/passlet-io-openapi.yml\n  - https://docs.passlet.io/developers/access-tokens.md\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server (https://mcp.passlet.io/mcp)\n  description: The MCP endpoint answers 401 with `WWW-Authenticate Bearer resource_metadata=...`\n    pointing at an RFC 9728 protected-resource document; clients sign in through the authorization\n    server at https://api.passlet.io/api/auth (authorization code + refresh token, public clients,\n    dynamic client registration).\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.passlet.io/api/auth/oauth2/authorize\n      tokenUrl: https://api.passlet.io/api/auth/oauth2/token\n\
  \      registrationUrl: https://api.passlet.io/api/auth/oauth2/register\n      scopes:\n      - openid\n      - profile\n      - email\n      - offline_access\n      - templates:read\n      - templates:write\n      - passes:read\n      - passes:write\n  sources:\n  - https://mcp.passlet.io/.well-known/oauth-protected-resource/mcp\n  - https://api.passlet.io/api/auth/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/passlet-io/authentication/passlet-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Apple Wallet
- Google Wallet
- Digital Passes
- Loyalty
- Ticketing
- Webhook
- MCP
---
