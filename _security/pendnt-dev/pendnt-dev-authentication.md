---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pendnt-dev-openapi-generated.yml
  format: yaml
  label: Pendnt API
  slug: pendnt-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendnt-dev/openapi/_ae-authored/pendnt-dev-openapi-generated.yml
auth_types: []
description: Authentication schemes for Pendnt
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pendnt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pendnt declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pendnt
provider_slug: pendnt-dev
scheme_count: 1
schemes:
- evidence: Every headless client that matters for agent work — Claude Code, the Agent SDK, Cursor, OpenClaw — accepts a plain bearer token in an HTTP header for a remote MCP server.
  header: Authorization
  how_to_obtain: Sign up at https://api.pendnt.dev/signup to get a permanent API key, or use the trial endpoint https://api.pendnt.dev/try?plain=1 which returns a 72‑hour trial key.
  location: header
  name: Bearer
  type: http-bearer
slug: pendnt-dev-authentication
source_filename: pendnt-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://pendnt.dev/guides/mcp-auth-headers
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pendnt.dev/guides/mcp-auth-headers\nsources:\n- https://pendnt.dev/guides/mcp-auth-headers\n- https://pendnt.dev/docs/\n- https://pendnt.dev/docs/\ndescription: Authentication schemes for Pendnt\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every headless client that matters for agent work — Claude Code, the Agent SDK, Cursor, OpenClaw — accepts a plain bearer token in\n    an HTTP header for a remote MCP server.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up at https://api.pendnt.dev/signup to get a permanent API key, or use the trial endpoint https://api.pendnt.dev/try?plain=1\n    which returns a 72‑hour trial key.\ndocs: https://pendnt.dev/guides/mcp-auth-headers\n"
source_yaml_url: https://artifacts.apis.io/pendnt-dev/authentication/pendnt-dev-authentication.yml
summary_line: 1 scheme
tags:
- Automation
- Artificial Intelligence
- Agents
- Headless
- Cron
- Webhook
---
