---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: percia-ai-openapi.yml
  format: yaml
  label: Percia API
  slug: percia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percia-ai/openapi/percia-ai-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Percia Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Percia secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Percia
provider_slug: percia-ai
scheme_count: 3
schemes:
- in: cookie
  name: sessionCookie
  parameter: better-auth.session_token
  sources:
  - openapi/percia-ai-openapi.yml
  type: apiKey
- description: 'API key pk_live_<12 hex>_<secret>. Scopes: watches:read, watches:write, watches:delete, events:read, cameras:read, cameras:write, integrations:read, integrations:write, devices:write, hooks:write (opt-in, for REST hooks), context:write and signals:write (opt-in, advanced features, Percia engine). Each operation lists the scopes it needs in `security` and `x-percia-scopes`; destructive operations ('
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/percia-ai-openapi.yml
  type: http
- description: OAuth 2.1 authorization code with PKCE (S256) and dynamic client registration. An access token is accepted wherever a key is, with the same scopes (`security` lists them under `bearerAuth`).
  flows:
  - authorizationUrl: /api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 12
    tokenUrl: /api/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/percia-ai-openapi.yml
  type: oauth2
slug: percia-ai-authentication
source_filename: percia-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/percia-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: better-auth.session_token\n  sources:\n  - openapi/percia-ai-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key pk_live_<12 hex>_<secret>. Scopes: watches:read, watches:write, watches:delete,\n    events:read, cameras:read, cameras:write, integrations:read, integrations:write, devices:write,\n    hooks:write (opt-in, for REST hooks), context:write and signals:write (opt-in, advanced\n    features, Percia engine). Each operation lists the scopes it needs in `security` and `x-percia-scopes`;\n    destructive operations ('\n  sources:\n  - openapi/percia-ai-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /api/auth/oauth2/authorize\n\
  \    tokenUrl: /api/auth/oauth2/token\n    scopes: 12\n  description: OAuth 2.1 authorization code with PKCE (S256) and dynamic client registration.\n    An access token is accepted wherever a key is, with the same scopes (`security` lists them\n    under `bearerAuth`).\n  sources:\n  - openapi/percia-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/percia-ai/authentication/percia-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Computer Vision
- Camera
- Video Monitoring
- AI Agents
- Webhook
- MCP
---
