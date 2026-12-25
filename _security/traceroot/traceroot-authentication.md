---
anonymous_access: false
api_key_in: []
api_specs:
- filename: traceroot-account-api-openapi.yml
  format: yaml
  label: TraceRoot Account API
  slug: traceroot-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-account-api-openapi.yml
- filename: traceroot-alerts-api-openapi.yml
  format: yaml
  label: TraceRoot Alerts API
  slug: traceroot-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-alerts-api-openapi.yml
- filename: traceroot-dashboards-api-openapi.yml
  format: yaml
  label: TraceRoot Dashboards API
  slug: traceroot-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-dashboards-api-openapi.yml
- filename: traceroot-detectors-api-openapi.yml
  format: yaml
  label: TraceRoot Detectors API
  slug: traceroot-detectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-detectors-api-openapi.yml
- filename: traceroot-labels-api-openapi.yml
  format: yaml
  label: TraceRoot Labels API
  slug: traceroot-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-labels-api-openapi.yml
- filename: traceroot-loops-api-openapi.yml
  format: yaml
  label: TraceRoot Loops API
  slug: traceroot-loops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-loops-api-openapi.yml
- filename: traceroot-offline-eval-api-openapi.yml
  format: yaml
  label: TraceRoot Offline Eval API
  slug: traceroot-offline-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-offline-eval-api-openapi.yml
- filename: traceroot-sessions-api-openapi.yml
  format: yaml
  label: TraceRoot Sessions API
  slug: traceroot-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sessions-api-openapi.yml
- filename: traceroot-signals-api-openapi.yml
  format: yaml
  label: TraceRoot Signals API
  slug: traceroot-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-signals-api-openapi.yml
- filename: traceroot-sql-api-openapi.yml
  format: yaml
  label: TraceRoot SQL API
  slug: traceroot-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sql-api-openapi.yml
- filename: traceroot-traces-api-openapi.yml
  format: yaml
  label: TraceRoot Traces API
  slug: traceroot-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-traces-api-openapi.yml
- filename: traceroot-whoami-api-openapi.yml
  format: yaml
  label: TraceRoot Whoami API
  slug: traceroot-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-whoami-api-openapi.yml
- filename: traceroot-widgets-api-openapi.yml
  format: yaml
  label: TraceRoot Widgets API
  slug: traceroot-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-widgets-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TraceRoot Authentication
name_suffix: Authentication
oauth_flows: []
overview: TraceRoot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TraceRoot
provider_slug: traceroot
scheme_count: 1
schemes:
- description: 'Every request sends a credential as "Authorization: Bearer <credential>".'
  in_spec: true
  name: BearerAuth
  scheme: bearer
  type: http
slug: traceroot-authentication
source_filename: traceroot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://traceroot.ai/docs/api-reference/authentication.md\ndocs: https://traceroot.ai/docs/api-reference/authentication\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  in_spec: true\n  description: 'Every request sends a credential as \"Authorization: Bearer <credential>\".'\ncredentials:\n- name: Project API key\n  format: tr- followed by a UUID\n  scope: One project\n  lifetime: Until deleted, or until its optional expiry\n  access_levels: [Ingest (default), Read only, Admin]\n  note: Shown once at creation. Cannot list workspaces/projects or create, edit or delete resources (403).\n- name: Session token\n  format: An opaque string\n  scope: You, across every project you can access\n  lifetime: Your login session\n  note: Obtained through traceroot login (browser device flow); project-scoped reads need a project_id query parameter.\n- name: CLI access token\n  format: A JWT\n  scope: You, across every project\
  \ you can access\n  lifetime: 10 minutes\n  note: Minted by exchanging a session token at the web app's /api/cli/token route (documented; not called).\n- name: MCP OAuth\n  type: oauth2\n  scope_names: [mcp:read, offline_access]\n  metadata: https://mcp.traceroot.ai/.well-known/oauth-protected-resource/mcp\n  authorization_server: https://app.traceroot.ai/api/auth\n  docs: https://traceroot.ai/docs/mcp/get-started\n  note: The remote MCP server at https://mcp.traceroot.ai/mcp uses an OAuth sign-in; the user picks one project and approves. No API key is needed.\nerrors:\n  '400': project_id missing on a read with a user credential, or does not match the API key's project.\n  '401': Authorization header missing or malformed, credential invalid/expired/revoked, or a user credential sent to an API-key-only route.\n  '403': API key sent to a route needing a user login, insufficient key scope, or no access to the project.\n  '503': traceroot could not verify the credential; retry.\n"
source_yaml_url: https://artifacts.apis.io/traceroot/authentication/traceroot-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Observability
- Tracing
- LLM Evaluation
- Root Cause Analysis
- Open Source
- Developer Tools
---
