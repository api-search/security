---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: ZivTrack Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZivTrack declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ZivTrack
provider_slug: zivtrack-com
scheme_count: 2
schemes:
- note: No API key, OAuth flow or account; public and read-only.
  surface: MCP server
  type: none
  url: https://zivtrack.com/mcp
- note: A2A 1.0 over JSON-RPC, no authentication.
  surface: A2A agent
  type: none
  url: https://zivtrack.com/a2a
slug: zivtrack-com-authentication
source_filename: zivtrack-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ZivTrack authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://zivtrack.com/auth.md\ndocs: https://zivtrack.com/auth.md\nschemes:\n- surface: MCP server\n  url: https://zivtrack.com/mcp\n  type: none\n  note: No API key, OAuth flow or account; public and read-only.\n- surface: A2A agent\n  url: https://zivtrack.com/a2a\n  type: none\n  note: A2A 1.0 over JSON-RPC, no authentication.\nsummary:\n  quote: Everything zivtrack.com publishes for agents is public, read-only and unauthenticated on purpose. There is no API\n    key, no OAuth flow and no account to create.\n  oauth_metadata: auth.md states ZivTrack publishes no OAuth authorization server or protected resource metadata (both well-known\n    paths return 404).\n  application_api: The practitioner web app at app.zivtrack.com is a customer application; no public API for it is documented.\n"
source_yaml_url: https://artifacts.apis.io/zivtrack-com/authentication/zivtrack-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Mental Health
- Therapy
- Coaching
- Client Check-Ins
- Practice Management
- MCP
- A2A
- Agents
---
