---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aicharged-io-account-api-openapi.yml
  format: yaml
  label: aicharged.io Account API
  slug: aicharged-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-account-api-openapi.yml
- filename: aicharged-io-auth-api-openapi.yml
  format: yaml
  label: aicharged.io Auth API
  slug: aicharged-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-auth-api-openapi.yml
- filename: aicharged-io-discovery-api-openapi.yml
  format: yaml
  label: aicharged.io Discovery API
  slug: aicharged-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-discovery-api-openapi.yml
- filename: aicharged-io-integrations-api-openapi.yml
  format: yaml
  label: aicharged.io Integrations API
  slug: aicharged-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-integrations-api-openapi.yml
- filename: aicharged-io-mcp-api-openapi.yml
  format: yaml
  label: aicharged.io MCP API
  slug: aicharged-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-mcp-api-openapi.yml
- filename: aicharged-io-storage-api-openapi.yml
  format: yaml
  label: aicharged.io Storage API
  slug: aicharged-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-storage-api-openapi.yml
- filename: aicharged-io-tasks-api-openapi.yml
  format: yaml
  label: aicharged.io Tasks API
  slug: aicharged-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-tasks-api-openapi.yml
- filename: aicharged-io-tools-api-openapi.yml
  format: yaml
  label: aicharged.io Tools API
  slug: aicharged-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: aicharged.io Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: aicharged.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: aicharged.io
provider_slug: aicharged-io
scheme_count: 2
schemes:
- bearerFormat: aic_…
  description: API key in the Authorization header (never in a URL). Create one at https://aicharged.io/admin/account/api-keys, with `aicharged setup` (device login) or by self-registration. Keys carry scopes; a missing scope answers 403.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/aicharged-io-openapi.yml
  type: http
- description: 'OAuth 2.1 authorization code with PKCE (S256 only) and rotating refresh tokens, for clients that cannot send a static key (ChatGPT). Discovery: /.well-known/oauth-authorization-server and /.well-known/oauth-protected-resource.'
  flows:
  - authorizationUrl: https://aicharged.io/oauth/authorize
    flow: authorizationCode
    scopes: 26
    tokenUrl: https://aicharged.io/oauth/token
  name: oauth2
  sources:
  - openapi/aicharged-io-openapi.yml
  type: oauth2
slug: aicharged-io-authentication
source_filename: aicharged-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/aicharged-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: aic_…\n  description: API key in the Authorization header (never in a URL). Create one at https://aicharged.io/admin/account/api-keys,\n    with `aicharged setup` (device login) or by self-registration. Keys carry scopes; a missing\n    scope answers 403.\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://aicharged.io/oauth/authorize\n    tokenUrl: https://aicharged.io/oauth/token\n    scopes: 26\n  description: 'OAuth 2.1 authorization code with PKCE (S256 only) and rotating refresh tokens,\n    for clients that cannot send a static key (ChatGPT). Discovery: /.well-known/oauth-authorization-server\n    and /.well-known/oauth-protected-resource.'\n\
  \  sources:\n  - openapi/aicharged-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aicharged-io/authentication/aicharged-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- AI Agents
- MCP
- Image Generation
- Video
- Audio
- 3D
- Data
- Developer Tools
- CLI
---
