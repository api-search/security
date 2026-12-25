---
anonymous_access: false
api_key_in: []
api_specs:
- filename: waydev-openapi-generated.yml
  format: yaml
  label: Waydev API
  slug: waydev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waydev/openapi/_ae-authored/waydev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Waydev Authentication
name_suffix: Authentication
oauth_flows: []
overview: Waydev declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Waydev
provider_slug: waydev
scheme_count: 2
schemes:
- description: Tokens are prefixed with wdv_ and sent as an Authorization Bearer header. Tokens are created in the app (Settings > API) with one or more scopes (Admin, Stats, Deployments / Incidents); the value is shown once at generation.
  format: 'Authorization: Bearer <token>'
  header: Authorization
  id: apiToken
  insufficient_scope_status: 403
  missing_or_invalid_status: 401
  scheme: bearer
  scoped: true
  scopes_ref: scopes/waydev-scopes.yml
  sources:
  - https://docs.waydev.co/docs/api-docs.md
  - https://docs.waydev.co/docs/api.md
  token_prefix: wdv_
  type: http
- description: Separate MCP access tokens are created under Settings > MCP, with a name and an optional expiration (Never if none set).
  id: mcpAccessToken
  scheme: bearer
  sources:
  - https://docs.waydev.co/docs/waydev-mcp.md
  surface: Waydev MCP
  type: http
slug: waydev-authentication
source_filename: waydev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.waydev.co/docs/api-docs.md\ndocs: https://docs.waydev.co/docs/api-docs\nschemes:\n- id: apiToken\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer <token>'\n  token_prefix: wdv_\n  description: Tokens are prefixed with wdv_ and sent as an Authorization Bearer header. Tokens are created in the app (Settings > API) with one or more scopes (Admin, Stats, Deployments / Incidents); the value is shown once at generation.\n  scoped: true\n  scopes_ref: scopes/waydev-scopes.yml\n  insufficient_scope_status: 403\n  missing_or_invalid_status: 401\n  sources:\n  - https://docs.waydev.co/docs/api-docs.md\n  - https://docs.waydev.co/docs/api.md\n- id: mcpAccessToken\n  type: http\n  scheme: bearer\n  surface: Waydev MCP\n  description: Separate MCP access tokens are created under Settings > MCP, with a name and an optional expiration (Never if none set).\n  sources:\n  - https://docs.waydev.co/docs/waydev-mcp.md\n\
  interactive_login:\n  sso: SAML 2.0 (Okta, custom IdP) and 2FA apply to the web app, not to API tokens.\n  sources:\n  - https://docs.waydev.co/docs/samlsso.md\nnote: The AE-generated contract (openapi/_ae-authored) declares a generic apiKey in the authorization header; the docs specify the Bearer form with the wdv_ prefix.\n"
source_yaml_url: https://artifacts.apis.io/waydev/authentication/waydev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Engineering Intelligence
- Developer Productivity
- DORA Metrics
- Software Analytics
- AI Adoption
- DevOps
---
