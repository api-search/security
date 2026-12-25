---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Keystroke Authentication
name_suffix: Authentication
oauth_flows: []
overview: Keystroke declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Keystroke
provider_slug: keystroke
scheme_count: 2
schemes:
- description: Standard OAuth2 / JWT flows
  format: Bearer <token>
  header: Authorization
  name: bearer
  scheme: bearer
  type: http
- description: Simpler server-to-server integrations
  header: x-api-key
  in: header
  name: apiKey
  type: apiKey
slug: keystroke-authentication
source_filename: keystroke-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://raw.githubusercontent.com/keystrokehq/documentation/HEAD/api/overview.mdx\ndocs: https://github.com/keystrokehq/documentation/blob/HEAD/api/overview.mdx\nnote: Applies to the per-project Keystroke server (each user's deployment). Local dev servers are unauthenticated by default; the live GET /openapi.json requires no authentication. The CLI authenticates to the Keystroke platform with a browser device flow (cli/auth.mdx).\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer <token>\n  description: Standard OAuth2 / JWT flows\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: Simpler server-to-server integrations\nunauthenticated_status: 401\n"
source_yaml_url: https://artifacts.apis.io/keystroke/authentication/keystroke-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Workflow Automation
- Developer Tools
- Generative AI
- TypeScript
- MCP
---
