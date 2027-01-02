---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: aconite-io-account-api-openapi.yml
  format: yaml
  label: Plinth Account API
  slug: aconite-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-account-api-openapi.yml
- filename: aconite-io-admin-api-openapi.yml
  format: yaml
  label: Plinth Admin API
  slug: aconite-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-admin-api-openapi.yml
- filename: aconite-io-artifacts-api-openapi.yml
  format: yaml
  label: Plinth Artifacts API
  slug: aconite-io-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-artifacts-api-openapi.yml
- filename: aconite-io-auth-api-openapi.yml
  format: yaml
  label: Plinth Auth API
  slug: aconite-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-auth-api-openapi.yml
- filename: aconite-io-comments-api-openapi.yml
  format: yaml
  label: Plinth Comments API
  slug: aconite-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-comments-api-openapi.yml
- filename: aconite-io-connections-api-openapi.yml
  format: yaml
  label: Plinth Connections API
  slug: aconite-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-connections-api-openapi.yml
- filename: aconite-io-live-editing-api-openapi.yml
  format: yaml
  label: Plinth Live editing API
  slug: aconite-io-live-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-live-editing-api-openapi.yml
- filename: aconite-io-reports-api-openapi.yml
  format: yaml
  label: Plinth Reports API
  slug: aconite-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-reports-api-openapi.yml
- filename: aconite-io-shared-data-api-openapi.yml
  format: yaml
  label: Plinth Shared data API
  slug: aconite-io-shared-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-shared-data-api-openapi.yml
- filename: aconite-io-sharing-api-openapi.yml
  format: yaml
  label: Plinth Sharing API
  slug: aconite-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-sharing-api-openapi.yml
- filename: aconite-io-viewing-api-openapi.yml
  format: yaml
  label: Plinth Viewing API
  slug: aconite-io-viewing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-viewing-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Plinth Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plinth secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Plinth
provider_slug: aconite-io
scheme_count: 3
schemes:
- description: 'Personal access token (`plinth_pat_...`, created on the Connections page) or an OAuth 2.1 access token (`plinth_at_...`) from /oauth/token. Scopes: artifacts:read, artifacts:write, mentions, mentions:watch. In single-user mode with ADMIN_TOKEN set, that token also works.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/aconite-io-plinth-openapi.yml
  type: http
- description: Browser session after email sign-in. Host-only on APP_HOST.
  in: cookie
  name: sessionCookie
  parameter: __Host-plinth_session
  sources:
  - openapi/aconite-io-plinth-openapi.yml
  type: apiKey
- description: 'Double-submit CSRF token: the value of the `__Host-plinth_csrf` cookie. Required on POST, PUT, PATCH and DELETE without a bearer token. Cross-origin `Origin` headers are refused.'
  in: header
  name: csrfHeader
  parameter: x-plinth-csrf
  sources:
  - openapi/aconite-io-plinth-openapi.yml
  type: apiKey
slug: aconite-io-authentication
source_filename: aconite-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/aconite-io-plinth-openapi.yml\n- https://plinth.aconite.io/llms.txt\n- https://plinth.aconite.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Personal access token (`plinth_pat_...`, created on the Connections page) or an OAuth 2.1 access token (`plinth_at_...`) from /oauth/token. Scopes: artifacts:read, artifacts:write, mentions, mentions:watch. In single-user mode with ADMIN_TOKEN set, that token also works.'\n  sources:\n  - openapi/aconite-io-plinth-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: __Host-plinth_session\n  description: Browser session after email sign-in. Host-only on APP_HOST.\n  sources:\n  - openapi/aconite-io-plinth-openapi.yml\n- name: csrfHeader\n  type: apiKey\n  in: header\n  parameter: x-plinth-csrf\n  description:\
  \ 'Double-submit CSRF token: the value of the `__Host-plinth_csrf` cookie. Required on POST, PUT, PATCH and DELETE without a bearer token. Cross-origin `Origin` headers are refused.'\n  sources:\n  - openapi/aconite-io-plinth-openapi.yml\ndocs: https://github.com/mr0b0t0/plinth/blob/main/docs/mcp.md\noauth2:\n  flow: OAuth 2.1 authorization code with PKCE and dynamic client registration (documented in llms.txt)\n  issuer: https://plinth.aconite.io\n  authorization_endpoint: https://plinth.aconite.io/oauth/authorize\n  token_endpoint: https://plinth.aconite.io/oauth/token\n  registration_endpoint: https://plinth.aconite.io/oauth/register\n  scopes_supported:\n  - artifacts:read\n  - artifacts:write\n  - mentions\n  code_challenge_methods_supported:\n  - S256\n  note: The OpenAPI declares the OAuth access token only as an http bearer scheme; the OAuth authorization server metadata is served at /.well-known/oauth-authorization-server.\ntoken_prefixes:\n  personal_access_token: plinth_pat_\n\
  \  oauth_access_token: plinth_at_\n  upload_token: plinth_up_\n"
source_yaml_url: https://artifacts.apis.io/aconite-io/authentication/aconite-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- AI Agents
- MCP
- Artifact Hosting
- HTML Publishing
- Open Source
- Collaboration
- Developer Tools
---
