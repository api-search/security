---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: databuddy-alerts-api-openapi.yml
  format: yaml
  label: Databuddy Alerts API
  slug: databuddy-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-alerts-api-openapi.yml
- filename: databuddy-annotations-api-openapi.yml
  format: yaml
  label: Databuddy Annotations API
  slug: databuddy-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-annotations-api-openapi.yml
- filename: databuddy-api-keys-api-openapi.yml
  format: yaml
  label: Databuddy API keys API
  slug: databuddy-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-api-keys-api-openapi.yml
- filename: databuddy-autocomplete-api-openapi.yml
  format: yaml
  label: Databuddy Autocomplete API
  slug: databuddy-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-autocomplete-api-openapi.yml
- filename: databuddy-errors-api-openapi.yml
  format: yaml
  label: Databuddy Errors API
  slug: databuddy-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-errors-api-openapi.yml
- filename: databuddy-feedback-api-openapi.yml
  format: yaml
  label: Databuddy Feedback API
  slug: databuddy-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-feedback-api-openapi.yml
- filename: databuddy-flags-api-openapi.yml
  format: yaml
  label: Databuddy Flags API
  slug: databuddy-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-flags-api-openapi.yml
- filename: databuddy-funnels-api-openapi.yml
  format: yaml
  label: Databuddy Funnels API
  slug: databuddy-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-funnels-api-openapi.yml
- filename: databuddy-goals-api-openapi.yml
  format: yaml
  label: Databuddy Goals API
  slug: databuddy-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-goals-api-openapi.yml
- filename: databuddy-groups-api-openapi.yml
  format: yaml
  label: Databuddy Groups API
  slug: databuddy-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-groups-api-openapi.yml
- filename: databuddy-links-api-openapi.yml
  format: yaml
  label: Databuddy Links API
  slug: databuddy-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-links-api-openapi.yml
- filename: databuddy-organizations-api-openapi.yml
  format: yaml
  label: Databuddy Organizations API
  slug: databuddy-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-organizations-api-openapi.yml
- filename: databuddy-privacy-api-openapi.yml
  format: yaml
  label: Databuddy Privacy API
  slug: databuddy-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-privacy-api-openapi.yml
- filename: databuddy-profiles-api-openapi.yml
  format: yaml
  label: Databuddy Profiles API
  slug: databuddy-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-profiles-api-openapi.yml
- filename: databuddy-replays-api-openapi.yml
  format: yaml
  label: Databuddy Replays API
  slug: databuddy-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-replays-api-openapi.yml
- filename: databuddy-source-maps-api-openapi.yml
  format: yaml
  label: Databuddy Source maps API
  slug: databuddy-source-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-source-maps-api-openapi.yml
- filename: databuddy-sql-api-openapi.yml
  format: yaml
  label: Databuddy SQL API
  slug: databuddy-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-sql-api-openapi.yml
- filename: databuddy-status-pages-api-openapi.yml
  format: yaml
  label: Databuddy Status pages API
  slug: databuddy-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-status-pages-api-openapi.yml
- filename: databuddy-target-groups-api-openapi.yml
  format: yaml
  label: Databuddy Target groups API
  slug: databuddy-target-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-target-groups-api-openapi.yml
- filename: databuddy-tracker-api-openapi.yml
  format: yaml
  label: Databuddy Tracker API
  slug: databuddy-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-tracker-api-openapi.yml
- filename: databuddy-uptime-api-openapi.yml
  format: yaml
  label: Databuddy Uptime API
  slug: databuddy-uptime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-uptime-api-openapi.yml
- filename: databuddy-websites-api-openapi.yml
  format: yaml
  label: Databuddy Websites API
  slug: databuddy-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databuddy/openapi/databuddy-websites-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Databuddy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Databuddy secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Databuddy
provider_slug: databuddy
scheme_count: 3
schemes:
- alternate: 'Authorization: Bearer <api key>'
  description: Organization-scoped API key sent as x-api-key, or as Authorization Bearer. Keys are created in Organization settings -> API keys, carry scopes and a website allow-list, and the secret is shown once. Keys can be rotated (new secret, same key) or revoked (stops immediately, cannot be undone).
  in: header
  key_management_docs: https://www.databuddy.cc/docs/api-keys
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/databuddy-openapi.yml
  - https://www.databuddy.cc/docs/api/authentication.md
  - https://www.databuddy.cc/docs/api-keys.md
  type: apiKey
- applies_to: https://api.databuddy.cc/v1/mcp
  description: MCP clients (Claude, Codex, Cursor, VS Code, ChatGPT) sign in with the user's Databuddy account over OAuth; custom agents on an MCP SDK may send an API key instead. Protected-resource metadata is published at https://api.databuddy.cc/.well-known/oauth-protected-resource (documented, not called in this pass).
  name: mcp-oauth
  sources:
  - https://www.databuddy.cc/docs/api/authentication.md
  - https://www.databuddy.cc/docs/api/mcp.md
  type: oauth2
- applies_to: https://basket.databuddy.cc
  description: Browser event ingestion identifies the website by its public Client ID; server-side ingestion uses a key with the track:events scope.
  name: client-id
  sources:
  - https://www.databuddy.cc/docs/api.md
  type: public-identifier
slug: databuddy-authentication
source_filename: databuddy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.databuddy.cc/docs/api/authentication.md\ndocs: https://www.databuddy.cc/docs/api/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  alternate: 'Authorization: Bearer <api key>'\n  description: Organization-scoped API key sent as x-api-key, or as Authorization Bearer. Keys are created in Organization\n    settings -> API keys, carry scopes and a website allow-list, and the secret is shown once. Keys can be rotated (new secret,\n    same key) or revoked (stops immediately, cannot be undone).\n  key_management_docs: https://www.databuddy.cc/docs/api-keys\n  sources:\n  - openapi/databuddy-openapi.yml\n  - https://www.databuddy.cc/docs/api/authentication.md\n  - https://www.databuddy.cc/docs/api-keys.md\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://api.databuddy.cc/v1/mcp\n  description:\
  \ MCP clients (Claude, Codex, Cursor, VS Code, ChatGPT) sign in with the user's Databuddy account over OAuth;\n    custom agents on an MCP SDK may send an API key instead. Protected-resource metadata is published at\n    https://api.databuddy.cc/.well-known/oauth-protected-resource (documented, not called in this pass).\n  sources:\n  - https://www.databuddy.cc/docs/api/authentication.md\n  - https://www.databuddy.cc/docs/api/mcp.md\n- name: client-id\n  type: public-identifier\n  applies_to: https://basket.databuddy.cc\n  description: Browser event ingestion identifies the website by its public Client ID; server-side ingestion uses a key with\n    the track:events scope.\n  sources:\n  - https://www.databuddy.cc/docs/api.md\nerrors:\n- status: 401\n  code: AUTH_REQUIRED\n  fix: Send a key, or replace a revoked or expired one\n- status: 403\n  code: ACCESS_DENIED\n  fix: Add the missing scope, or give the key that website\nagent_discovery:\n  sign_in_walkthrough: https://www.databuddy.cc/auth.md\n\
  \  api_catalog: https://api.databuddy.cc/.well-known/api-catalog\n  mcp_oauth_metadata: https://api.databuddy.cc/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/databuddy/authentication/databuddy-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Analytics
- Web Analytics
- Product Analytics
- Privacy
- Open Source
- Observability
- MCP
---
