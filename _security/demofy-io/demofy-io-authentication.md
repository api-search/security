---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: demofy-io-jobs-api-openapi.yml
  format: yaml
  label: Demofy Jobs API
  slug: demofy-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demofy-io/openapi/demofy-io-jobs-api-openapi.yml
- filename: demofy-io-voices-api-openapi.yml
  format: yaml
  label: Demofy Voices API
  slug: demofy-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demofy-io/openapi/demofy-io-voices-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Demofy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Demofy secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Demofy
provider_slug: demofy-io
scheme_count: 4
schemes:
- description: 'An API key from Settings, API keys, sent as "Authorization: Bearer <key>". The key is shown once and stored only as a hash; an account holds up to 10 keys at once. A key acts as the account in the workspace that was active when it was made, limited to the permissions it was created with (e.g. read-only keys can list and read but not create or delete).'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/demofy-io-openapi.yml
  - https://demofy.io/docs/api
  type: http
- description: 'The same API key, sent as "x-api-key: <key>" instead of the Authorization header.'
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/demofy-io-openapi.yml
  - https://demofy.io/docs/api
  type: apiKey
- applies_to: https://app.demofy.io/api/mcp (MCP server only)
  description: 'Documented for the MCP server: OAuth 2.1 authorization code with PKCE (S256), rotating refresh tokens (request offline_access), dynamic client registration or a client ID metadata document, public clients allowed. Tokens are audience-bound to resource https://app.demofy.io/api/mcp. Unauthenticated requests get 401 with WWW-Authenticate: Bearer resource_metadata pointing at https://app.demofy.io/.well-known/oauth-protected-resource/api/mcp; authorization server metadata at https://app.demofy.io/.well-known/oauth-authorization-server.'
  name: mcpOAuth
  sources:
  - https://demofy.io/docs/mcp
  type: oauth2
- description: Without a key, a request rides on the browser session cookie of a signed-in account. Since 29 November 2026 guest sessions create nothing.
  name: sessionCookie
  sources:
  - https://demofy.io/docs/api
  type: cookie
slug: demofy-io-authentication
source_filename: demofy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://demofy.io/docs/api\ndocs: https://demofy.io/docs/api\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'An API key from Settings, API keys, sent as \"Authorization: Bearer <key>\". The key is shown once and stored only as a hash; an account holds up to 10 keys at once. A key acts as the account\n    in the workspace that was active when it was made, limited to the permissions it was created with (e.g. read-only keys can list and read but not create or delete).'\n  sources:\n  - openapi/demofy-io-openapi.yml\n  - https://demofy.io/docs/api\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'The same API key, sent as \"x-api-key: <key>\" instead of the Authorization header.'\n  sources:\n  - openapi/demofy-io-openapi.yml\n  - https://demofy.io/docs/api\n- name: mcpOAuth\n\
  \  type: oauth2\n  applies_to: https://app.demofy.io/api/mcp (MCP server only)\n  description: 'Documented for the MCP server: OAuth 2.1 authorization code with PKCE (S256), rotating refresh tokens (request offline_access), dynamic client registration or a client ID metadata document,\n    public clients allowed. Tokens are audience-bound to resource https://app.demofy.io/api/mcp. Unauthenticated requests get 401 with WWW-Authenticate: Bearer resource_metadata pointing at https://app.demofy.io/.well-known/oauth-protected-resource/api/mcp;\n    authorization server metadata at https://app.demofy.io/.well-known/oauth-authorization-server.'\n  sources:\n  - https://demofy.io/docs/mcp\n- name: sessionCookie\n  type: cookie\n  description: Without a key, a request rides on the browser session cookie of a signed-in account. Since 29 November 2026 guest sessions create nothing.\n  sources:\n  - https://demofy.io/docs/api\nerrors:\n  '401': 'A key that is wrong or revoked; or a create with neither\
  \ key nor session cookie ({ \"error\": \"unauthenticated\", \"message\": \"…\" }).'\n  '403': A key used outside the job, connection, voice, media-library and support endpoints; a key whose workspace you have left; or a request outside the key's permissions (sentence names the permission\n    needed).\ndocs_also:\n- https://demofy.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/demofy-io/authentication/demofy-io-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Product Demos
- Video Generation
- Screen Recording
- AI Agents
- MCP
- Software-as-a-Service
- Marketing
---
