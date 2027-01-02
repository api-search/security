---
anonymous_access: false
api_key_in: []
api_specs:
- filename: logfrog-io-openapi-generated.yml
  format: yaml
  label: LogFrog Ingest and Widget HTTP API
  slug: logfrog-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logfrog-io/openapi/_ae-authored/logfrog-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LogFrog Authentication
name_suffix: Authentication
oauth_flows: []
overview: LogFrog declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LogFrog
provider_slug: logfrog-io
scheme_count: 3
schemes:
- applies_to:
  - https://api.logfrog.io/api/mcp
  - '@logfrog/cli'
  authorization_endpoint: https://api.logfrog.io/authorize
  dynamic_client_registration: true
  evidence: https://api.logfrog.io/.well-known/oauth-authorization-server
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.logfrog.io/
  name: oauth2
  pkce: S256
  registration_endpoint: https://api.logfrog.io/register
  revocation_endpoint: https://api.logfrog.io/revoke
  scopes:
  - telemetry:read
  - source-maps:write
  token_endpoint: https://api.logfrog.io/token
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  type: oauth2
- applies_to:
  - https://api.logfrog.io/api/mcp
  - POST /api/errors/releases
  - POST /api/errors/sourcemaps
  evidence: https://logfrog.io/docs/mcp-setup
  format: Bearer lf_live_...
  header: Authorization
  key_prefix: lf_live_
  name: apiKey
  scheme: bearer
  scope: one project; hashed at rest; revocable from Project Settings
  type: http
- description: Each log source and trace source has its own private ingest URL (/api/logs/ingest/{token}, /api/traces/ingest/{token}); treat the token like an API key. Sentry-compatible DSN carries the ingest token as the userinfo.
  evidence: https://logfrog.io/docs/log-ingest
  location: path
  name: ingestToken
  type: url-token
slug: logfrog-io-authentication
source_filename: logfrog-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://logfrog.io/docs/mcp-setup\n- https://logfrog.io/security\n- https://api.logfrog.io/.well-known/oauth-authorization-server\ndocs: https://logfrog.io/docs/mcp-setup\nsummary: Hosted MCP uses OAuth 2.1 with PKCE (S256) and per-project consent; headless agents, CI and the stdio MCP\n  use a project-scoped Bearer API key (lf_live_ prefix); ingest endpoints authenticate with a secret token embedded\n  in the ingest URL; the CLI signs in with browser OAuth scoped to source-maps:write.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://api.logfrog.io/\n  authorization_endpoint: https://api.logfrog.io/authorize\n  token_endpoint: https://api.logfrog.io/token\n  revocation_endpoint: https://api.logfrog.io/revoke\n  registration_endpoint: https://api.logfrog.io/register\n  dynamic_client_registration: true\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n\
  \  - client_secret_post\n  - none\n  scopes:\n  - telemetry:read\n  - source-maps:write\n  applies_to:\n  - https://api.logfrog.io/api/mcp\n  - '@logfrog/cli'\n  evidence: https://api.logfrog.io/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer lf_live_...\n  key_prefix: lf_live_\n  scope: one project; hashed at rest; revocable from Project Settings\n  applies_to:\n  - https://api.logfrog.io/api/mcp\n  - POST /api/errors/releases\n  - POST /api/errors/sourcemaps\n  evidence: https://logfrog.io/docs/mcp-setup\n- name: ingestToken\n  type: url-token\n  location: path\n  description: Each log source and trace source has its own private ingest URL (/api/logs/ingest/{token}, /api/traces/ingest/{token});\n    treat the token like an API key. Sentry-compatible DSN carries the ingest token as the userinfo.\n  evidence: https://logfrog.io/docs/log-ingest\n"
source_yaml_url: https://artifacts.apis.io/logfrog-io/authentication/logfrog-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Analytics
- Session Replay
- Error Tracking
- Observability
- Logging
- MCP
- AI Agents
---
