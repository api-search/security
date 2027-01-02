---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opslane-openapi-generated.yml
  format: yaml
  label: Opslane API
  slug: opslane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opslane/openapi/_ae-authored/opslane-openapi-generated.yml
auth_types: []
description: Opslane uses three project-scoped key types (ingest opslane_pk_, source-map opslane_sk_, MCP opslane_ak_), a poll token for agent setup sessions, signed-in dashboard session cookies, and HMAC-verified GitHub webhooks.
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: Opslane Authentication
name_suffix: Authentication
oauth_flows: []
overview: Opslane declares 7 security scheme(s) across its OpenAPI definitions.
provider_name: Opslane
provider_slug: opslane
scheme_count: 7
schemes:
- evidence: The SDK refuses any key that doesn’t start with opslane_pk_ .
  header: X-API-Key
  how_to_obtain: Issued when a project is created; also created from Project settings → API keys.
  location: header
  name: Ingest key
  prefix: opslane_pk_
  type: apiKey
  used_by: SDK ingest routes (/api/v1/events, /api/v1/replays/*, /api/v1/sessions/*, /api/v1/ingest/ping); public, origin-gated on browser requests, rate-limited per project.
- header: X-API-Key
  how_to_obtain: Project settings → API keys, or mint-key -scope sourcemaps on a self-host.
  location: header
  name: Source-map key
  prefix: opslane_sk_
  type: apiKey
  used_by: PUT /api/v1/sourcemaps/{debugID}
- expiry: optional expiry; revocable
  how_to_obtain: Project settings → API keys in the dashboard (scope api).
  name: MCP key
  prefix: opslane_ak_
  scheme: bearer
  type: http
  used_by: POST /mcp
- header: X-Opslane-Poll-Token
  location: header
  name: Poll token
  type: apiKey
  used_by: /api/v1/agent/poll/{sessionID}/* for one two-hour agent setup session
- location: cookie
  name: Dashboard session
  note: Session cookies issued by the configured identity provider sign-in; /auth/refresh rotates them.
  type: apiKey
  used_by: Signed-in dashboard routes
- flows:
    authorizationCode:
      authorizationUrl: /oauth/authorize
      pkce: true
      tokenUrl: /oauth/token
  name: PKCE authorization
  note: 'Documented routes: GET+POST /oauth/authorize begins an authorization request using PKCE; POST /oauth/token exchanges a PKCE authorization code for a session token. Read from the docs, not called.'
  type: oauth2
- name: GitHub webhook signature
  type: hmac
  used_by: POST /api/v1/github/webhook
slug: opslane-authentication
source_filename: opslane-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.opslane.com/guides/api-keys/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local), upgraded by hand from the docs\nsource: https://docs.opslane.com/guides/api-keys/\nsources:\n- https://docs.opslane.com/guides/api-keys/\n- https://docs.opslane.com/reference/http-routes/\n- https://docs.opslane.com/guides/mcp/\n- https://docs.opslane.com/quickstart/self-host/\ndescription: Opslane uses three project-scoped key types (ingest opslane_pk_, source-map opslane_sk_, MCP opslane_ak_), a poll token for agent setup sessions, signed-in dashboard session cookies, and HMAC-verified\n  GitHub webhooks.\nschemes:\n- type: apiKey\n  name: Ingest key\n  location: header\n  header: X-API-Key\n  prefix: opslane_pk_\n  evidence: The SDK refuses any key that doesn’t start with opslane_pk_ .\n  how_to_obtain: Issued when a project is created; also created from Project settings → API keys.\n  used_by: SDK ingest routes (/api/v1/events, /api/v1/replays/*, /api/v1/sessions/*, /api/v1/ingest/ping);\
  \ public, origin-gated on browser requests, rate-limited per project.\n- type: apiKey\n  name: Source-map key\n  location: header\n  header: X-API-Key\n  prefix: opslane_sk_\n  used_by: PUT /api/v1/sourcemaps/{debugID}\n  how_to_obtain: Project settings → API keys, or mint-key -scope sourcemaps on a self-host.\n- type: http\n  scheme: bearer\n  name: MCP key\n  prefix: opslane_ak_\n  used_by: POST /mcp\n  expiry: optional expiry; revocable\n  how_to_obtain: Project settings → API keys in the dashboard (scope api).\n- type: apiKey\n  name: Poll token\n  location: header\n  header: X-Opslane-Poll-Token\n  used_by: /api/v1/agent/poll/{sessionID}/* for one two-hour agent setup session\n- type: apiKey\n  name: Dashboard session\n  location: cookie\n  used_by: Signed-in dashboard routes\n  note: Session cookies issued by the configured identity provider sign-in; /auth/refresh rotates them.\n- type: oauth2\n  name: PKCE authorization\n  flows:\n    authorizationCode:\n      authorizationUrl:\
  \ /oauth/authorize\n      tokenUrl: /oauth/token\n      pkce: true\n  note: 'Documented routes: GET+POST /oauth/authorize begins an authorization request using PKCE; POST /oauth/token exchanges a PKCE authorization code for a session token. Read from the docs, not called.'\n- type: hmac\n  name: GitHub webhook signature\n  used_by: POST /api/v1/github/webhook\nnote: Keys are not sent as query parameters. Creating a key never revokes an old one, so keys can overlap during rotation.\ndocs: https://docs.opslane.com/guides/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/opslane/authentication/opslane-authentication.yml
summary_line: 7 schemes
tags:
- Company
- Error Monitoring
- Session Replay
- Developer Tools
- AI Agents
- MCP
- Open Source
- Debugging
---
