---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skillhook-dev-account-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Account API
  slug: skillhook-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-account-api-openapi.yml
- filename: skillhook-dev-billing-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Billing API
  slug: skillhook-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-billing-api-openapi.yml
- filename: skillhook-dev-deliveries-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Deliveries API
  slug: skillhook-dev-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-deliveries-api-openapi.yml
- filename: skillhook-dev-feedback-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Feedback API
  slug: skillhook-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-feedback-api-openapi.yml
- filename: skillhook-dev-jobs-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Jobs API
  slug: skillhook-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-jobs-api-openapi.yml
- filename: skillhook-dev-machines-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Machines API
  slug: skillhook-dev-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-machines-api-openapi.yml
- filename: skillhook-dev-skills-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Skills API
  slug: skillhook-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-skills-api-openapi.yml
- filename: skillhook-dev-support-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Support API
  slug: skillhook-dev-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-support-api-openapi.yml
- filename: skillhook-dev-tools-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Tools API
  slug: skillhook-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Skillhook Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skillhook Cloud secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Skillhook Cloud
provider_slug: skillhook-dev
scheme_count: 3
schemes:
- applies_to:
  - /api/v1
  - /api/mcp
  bearerFormat: shc_ organisation API key
  description: 'An organisation API key from Settings → API keys. Scopes: fleet:read (reads), fleet:run (also acts), fleet:admin (also changes).'
  expiry: Keys can carry an expiry date; past it, a key is refused exactly like a revoked one.
  key_format: shc_…
  name: bearerAuth
  placement: Send the key as a bearer token on every request to /api/v1 and /api/mcp, never in a URL or a query string.
  scheme: bearer
  sources:
  - openapi/skillhook-dev-openapi.yml
  - https://skillhook.dev/docs/keys.md
  storage: The key is shown once and stored as a peppered HMAC-SHA256 hash; nobody, including the Skillhook team, can read it back.
  type: http
- description: Chat clients (claude.ai, ChatGPT, MCP Inspector) connecting to the hosted MCP server at https://skillhook.dev/api/mcp sign in instead of holding a key. An unauthenticated request is answered with where the OAuth metadata is, the client registers itself with Skillhook Cloud's authorization server (Supabase Auth), and the browser opens a consent screen that picks one organisation. Documented only; not declared in openapi.json.
  dynamic_client_registration: true
  name: mcp-connector-oauth
  sources:
  - https://skillhook.dev/docs/mcp.md
  type: oauth2
- description: skillhook cloud login signs in with the browser as RFC 8628 describes for devices (shows a code, opens /activate, a member/admin/owner approves an organisation and access level); the terminal polls and receives a newly minted organisation API key once. Read from the docs; these endpoints were not called.
  name: cli-device-authorization
  sources:
  - https://skillhook.dev/docs/keys.md
  type: device-authorization
slug: skillhook-dev-authentication
source_filename: skillhook-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://skillhook.dev/docs/keys.md\ndocs: https://skillhook.dev/docs/keys\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: shc_ organisation API key\n  description: 'An organisation API key from Settings → API keys. Scopes: fleet:read (reads),\n    fleet:run (also acts), fleet:admin (also changes).'\n  applies_to:\n  - /api/v1\n  - /api/mcp\n  key_format: shc_…\n  storage: The key is shown once and stored as a peppered HMAC-SHA256 hash; nobody, including the Skillhook team, can read it back.\n  expiry: Keys can carry an expiry date; past it, a key is refused exactly like a revoked one.\n  placement: Send the key as a bearer token on every request to /api/v1 and /api/mcp, never in a URL or a query string.\n  sources:\n  - openapi/skillhook-dev-openapi.yml\n  - https://skillhook.dev/docs/keys.md\n- name: mcp-connector-oauth\n  type: oauth2\n  description:\
  \ Chat clients (claude.ai, ChatGPT, MCP Inspector) connecting to the hosted MCP server at https://skillhook.dev/api/mcp sign in instead of holding a key. An unauthenticated request is answered with where the OAuth metadata is, the client registers itself with Skillhook Cloud's authorization server (Supabase Auth), and the browser opens a consent screen that picks one organisation. Documented only; not declared in openapi.json.\n  dynamic_client_registration: true\n  sources:\n  - https://skillhook.dev/docs/mcp.md\n- name: cli-device-authorization\n  type: device-authorization\n  description: skillhook cloud login signs in with the browser as RFC 8628 describes for devices (shows a code, opens /activate, a member/admin/owner approves an organisation and access level); the terminal polls and receives a newly minted organisation API key once. Read from the docs; these endpoints were not called.\n  sources:\n  - https://skillhook.dev/docs/keys.md\nnon_interactive:\n  env_vars:\n  - SKILLHOOK_CLOUD_API_KEY\n\
  \  - SKILLHOOK_CLOUD_API_URL\n  note: Setting both variables in the environment does what login does, for CI and scripts.\nerrors:\n- status: 401\n  code: unauthorized\n  meaning: no bearer token in the header (answer carries WWW-Authenticate Bearer)\n- status: 401\n  code: invalid_key\n  meaning: the key is unknown, revoked or expired\n- status: 403\n  code: forbidden\n  meaning: the operation needs a wider scope; the message names it\nrotation:\n- Create a new key with the same scope.\n- Put it where the old one was.\n- Revoke the old key. Anything still using it gets 401 invalid_key at once.\n"
source_yaml_url: https://artifacts.apis.io/skillhook-dev/authentication/skillhook-dev-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- AI Agents
- Webhooks
- Agent Skills
- Claude Code
- Codex
- Automation
- MCP
---
