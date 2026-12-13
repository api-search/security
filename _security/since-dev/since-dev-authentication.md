---
anonymous_access: false
api_key_in: []
api_specs:
- filename: since-dev-agent-api-openapi.yml
  format: yaml
  label: Since.dev Agent API
  slug: since-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-agent-api-openapi.yml
- filename: since-dev-calendar-api-openapi.yml
  format: yaml
  label: Since.dev Calendar API
  slug: since-dev-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-api-openapi.yml
- filename: since-dev-calendar-ics-api-openapi.yml
  format: yaml
  label: Since.dev Calendar.ics API
  slug: since-dev-calendar-ics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-ics-api-openapi.yml
- filename: since-dev-calendar-rss-api-openapi.yml
  format: yaml
  label: Since.dev Calendar.rss API
  slug: since-dev-calendar-rss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-rss-api-openapi.yml
- filename: since-dev-changes-api-openapi.yml
  format: yaml
  label: Since.dev Changes API
  slug: since-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-changes-api-openapi.yml
- filename: since-dev-changes-ics-api-openapi.yml
  format: yaml
  label: Since.dev Changes.ics API
  slug: since-dev-changes-ics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-changes-ics-api-openapi.yml
- filename: since-dev-check-api-openapi.yml
  format: yaml
  label: Since.dev Check API
  slug: since-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-check-api-openapi.yml
- filename: since-dev-impact-api-openapi.yml
  format: yaml
  label: Since.dev Impact API
  slug: since-dev-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-impact-api-openapi.yml
- filename: since-dev-index-api-openapi.yml
  format: yaml
  label: Since.dev Index API
  slug: since-dev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-index-api-openapi.yml
- filename: since-dev-packages-api-openapi.yml
  format: yaml
  label: Since.dev Packages API
  slug: since-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-packages-api-openapi.yml
- filename: since-dev-repos-api-openapi.yml
  format: yaml
  label: Since.dev Repos API
  slug: since-dev-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-repos-api-openapi.yml
- filename: since-dev-scan-api-openapi.yml
  format: yaml
  label: Since.dev Scan API
  slug: since-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-scan-api-openapi.yml
- filename: since-dev-since-api-openapi.yml
  format: yaml
  label: Since.dev Since API
  slug: since-dev-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-since-api-openapi.yml
- filename: since-dev-stack-api-openapi.yml
  format: yaml
  label: Since.dev Stack API
  slug: since-dev-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-stack-api-openapi.yml
- filename: since-dev-stats-api-openapi.yml
  format: yaml
  label: Since.dev Stats API
  slug: since-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-stats-api-openapi.yml
- filename: since-dev-watches-api-openapi.yml
  format: yaml
  label: Since.dev Watches API
  slug: since-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-watches-api-openapi.yml
- filename: since-dev-webhooks-api-openapi.yml
  format: yaml
  label: Since.dev Webhooks API
  slug: since-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Since.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: Since.dev secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Since.dev
provider_slug: since-dev
scheme_count: 3
schemes:
- description: An API key created in the Since.dev app, sent as a bearer token.
  docs_quote: Every request carries an API key as a bearer token. Keys look like `sc_live_<prefix>_<secret>` and are shown once at creation.
  header: Authorization
  in: header
  key_format: sc_live_<prefix>_<secret>
  name: apiKey
  scheme: bearer
  scope: A key belongs to a workspace, not to a person. It reaches every connected repository in that workspace, over the HTTP API and the MCP server.
  sources:
  - openapi/since-dev-openapi.yml
  - https://since.dev/docs#auth
  type: http
- description: An agent calls POST /v1/agent/register with the user's email and shows a link and code; after the person approves in the browser, polling POST /v1/agent/token returns a new workspace API key. Poll errors are authorization_pending, slow_down, expired_token, access_denied and invalid_grant. Documented only; not exercised by this pipeline.
  name: agent-device-flow
  operations:
  - agent.register
  - agent.token
  sources:
  - https://since.dev/docs#auth
  - https://since.dev/auth.md
  type: device-authorization (provider-specific)
- description: Browser sign-in is a second way in for MCP clients only; the first tool call opens a sign-in in the browser.
  name: mcp-browser-sign-in
  sources:
  - https://since.dev/docs#auth
  type: browser sign-in (MCP clients only)
slug: since-dev-authentication
source_filename: since-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://since.dev/docs#auth\ndocs: https://since.dev/docs#auth\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: An API key created in the Since.dev app, sent as a bearer token.\n  key_format: sc_live_<prefix>_<secret>\n  docs_quote: Every request carries an API key as a bearer token. Keys look like `sc_live_<prefix>_<secret>` and are shown once at creation.\n  scope: A key belongs to a workspace, not to a person. It reaches every connected repository in that workspace, over the HTTP API and the MCP server.\n  sources:\n  - openapi/since-dev-openapi.yml\n  - https://since.dev/docs#auth\n- name: agent-device-flow\n  type: device-authorization (provider-specific)\n  description: An agent calls POST /v1/agent/register with the user's email and shows a link and code; after the person approves in the browser, polling POST /v1/agent/token\
  \ returns a new workspace API key. Poll errors are authorization_pending, slow_down, expired_token, access_denied and invalid_grant. Documented only; not exercised by this pipeline.\n  operations:\n  - agent.register\n  - agent.token\n  sources:\n  - https://since.dev/docs#auth\n  - https://since.dev/auth.md\n- name: mcp-browser-sign-in\n  type: browser sign-in (MCP clients only)\n  description: Browser sign-in is a second way in for MCP clients only; the first tool call opens a sign-in in the browser.\n  sources:\n  - https://since.dev/docs#auth\nnotes:\n- There are no sandbox keys; the docs say to use a Free workspace to evaluate the API.\n- A missing, malformed, unknown, revoked or expired key, and any key of a paused workspace, all return 401 unauthorized.\n- The API allows cross-origin calls, but the docs warn that a key in browser code is public.\n"
source_yaml_url: https://artifacts.apis.io/since-dev/authentication/since-dev-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Dependency Management
- Software Maintenance
- Breaking Changes
- Developer Tools
- MCP
- AI Agents
- Package Registries
---
