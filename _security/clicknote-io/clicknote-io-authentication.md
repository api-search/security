---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clicknote-io-events-api-openapi.yml
  format: yaml
  label: ClickNote Events API
  slug: clicknote-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-events-api-openapi.yml
- filename: clicknote-io-notes-api-openapi.yml
  format: yaml
  label: ClickNote Notes API
  slug: clicknote-io-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-notes-api-openapi.yml
- filename: clicknote-io-openapi-json-api-openapi.yml
  format: yaml
  label: ClickNote Openapi.json API
  slug: clicknote-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-openapi-json-api-openapi.yml
- filename: clicknote-io-projects-api-openapi.yml
  format: yaml
  label: ClickNote Projects API
  slug: clicknote-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-projects-api-openapi.yml
- filename: clicknote-io-replies-api-openapi.yml
  format: yaml
  label: ClickNote Replies API
  slug: clicknote-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-replies-api-openapi.yml
- filename: clicknote-io-rounds-api-openapi.yml
  format: yaml
  label: ClickNote Rounds API
  slug: clicknote-io-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-rounds-api-openapi.yml
- filename: clicknote-io-webhooks-api-openapi.yml
  format: yaml
  label: ClickNote Webhooks API
  slug: clicknote-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-webhooks-api-openapi.yml
- filename: clicknote-io-workspace-api-openapi.yml
  format: yaml
  label: ClickNote Workspace API
  slug: clicknote-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-workspace-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ClickNote Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClickNote secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ClickNote
provider_slug: clicknote-io
scheme_count: 2
schemes:
- description: An API key ("fbk_..."), made in ClickNote under Settings, API keys
  header: 'Authorization: Bearer <key>'
  key_prefix: fbk_
  levels:
  - Notes only
  - Notes and projects
  - The whole workspace
  location: header
  name: apiKey
  note: Keys are made by the workspace owner and admins under Settings, API keys, shown once, scoped to one workspace; a key below the level an endpoint needs gets a 403 insufficient_level. The same keys work with the MCP endpoint.
  scheme: bearer
  sources:
  - openapi/clicknote-io-openapi.yml
  type: http
- dynamic_client_registration: https://app.clicknote.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.clicknote.io/admin/authorize
      scopes:
        notes: Notes only
        projects: Notes and projects
        workspace: The whole workspace
      tokenUrl: https://app.clicknote.io/oauth/token
  name: mcp-oauth
  note: MCP clients such as Claude, ChatGPT, Claude Code, Codex and Google Antigravity connect by signing in; the app works as the person who allowed it, at the level they choose.
  sources:
  - https://app.clicknote.io/.well-known/oauth-authorization-server
  - https://app.clicknote.io/.well-known/oauth-protected-resource
  - https://clicknote.io/docs/mcp
  surface: https://app.clicknote.io/mcp
  type: oauth2
slug: clicknote-io-authentication
source_filename: clicknote-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://clicknote.io/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An API key (\"fbk_...\"), made in ClickNote under Settings, API keys\n  sources:\n  - openapi/clicknote-io-openapi.yml\n  location: header\n  header: 'Authorization: Bearer <key>'\n  key_prefix: fbk_\n  levels:\n  - Notes only\n  - Notes and projects\n  - The whole workspace\n  note: Keys are made by the workspace owner and admins under Settings, API keys, shown once, scoped to one workspace; a key below the level an endpoint needs gets a 403 insufficient_level. The same keys work with the MCP endpoint.\n- name: mcp-oauth\n  type: oauth2\n  surface: https://app.clicknote.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.clicknote.io/admin/authorize\n      tokenUrl: https://app.clicknote.io/oauth/token\n      scopes:\n        notes: Notes only\n        projects:\
  \ Notes and projects\n        workspace: The whole workspace\n  dynamic_client_registration: https://app.clicknote.io/oauth/register\n  sources:\n  - https://app.clicknote.io/.well-known/oauth-authorization-server\n  - https://app.clicknote.io/.well-known/oauth-protected-resource\n  - https://clicknote.io/docs/mcp\n  note: MCP clients such as Claude, ChatGPT, Claude Code, Codex and Google Antigravity connect by signing in; the app works as the person who allowed it, at the level they choose.\ndocs: https://clicknote.io/docs/api\n"
source_yaml_url: https://artifacts.apis.io/clicknote-io/authentication/clicknote-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Website Feedback
- Visual Feedback
- Bug Reporting
- Agencies
- Webhook
- MCP
- White Label
---
