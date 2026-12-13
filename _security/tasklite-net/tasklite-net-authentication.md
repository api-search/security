---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tasklite-net-openapi-generated.yml
  format: yaml
  label: TaskLite API
  slug: tasklite-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklite-net/openapi/_ae-authored/tasklite-net-openapi-generated.yml
auth_types: []
description: Authentication methods for TaskLite MCP servers
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TaskLite Authentication
name_suffix: Authentication
oauth_flows: []
overview: TaskLite declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TaskLite
provider_slug: tasklite-net
scheme_count: 2
schemes:
- evidence: 'Or with a personal API key (TaskLite app, Settings, Integrations, API keys), which is what CI and scripts use: claude mcp add --transport http tasklite https://mcp.tasklite.net/mcp \ --header "Authorization: Bearer tl_your_key"'
  header: Authorization
  how_to_obtain: Generate a personal API key in the TaskLite app under Settings → Integrations → API keys
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: Add https://mcp.tasklite.net/mcp , sign in with TaskLite in the OAuth window, then enable the connector inside a chat.
  how_to_obtain: Sign in via the OAuth flow presented by the TaskLite server (browser window)
  name: OAuth
  type: oauth2
slug: tasklite-net-authentication
source_filename: tasklite-net-authentication.yml
source_heading: Authentication Profile
source_url: https://tasklite.net/docs/guides/connector-from-cursor-codex-desktop
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tasklite.net/docs/guides/connector-from-cursor-codex-desktop\nsources:\n- https://tasklite.net/docs/guides/connector-from-cursor-codex-desktop\ndescription: Authentication methods for TaskLite MCP servers\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Or with a personal API key (TaskLite app, Settings, Integrations, API keys), which is what CI and scripts use: claude mcp add --transport\n    http tasklite https://mcp.tasklite.net/mcp \\ --header \"Authorization: Bearer tl_your_key\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal API key in the TaskLite app under Settings → Integrations → API keys\n- type: oauth2\n  name: OAuth\n  evidence: Add https://mcp.tasklite.net/mcp , sign in with TaskLite in the OAuth window, then enable the connector inside a chat.\n  how_to_obtain: Sign in via the OAuth flow presented by the\
  \ TaskLite server (browser window)\ndocs: https://tasklite.net/docs/guides/connector-from-cursor-codex-desktop\n"
source_yaml_url: https://artifacts.apis.io/tasklite-net/authentication/tasklite-net-authentication.yml
summary_line: 2 schemes
tags:
- Business
- CRM
- Project Management
- Artificial Intelligence
---
