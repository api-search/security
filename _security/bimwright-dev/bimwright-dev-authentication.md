---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BIMwright Authentication
name_suffix: Authentication
oauth_flows: []
overview: BIMwright declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BIMwright
provider_slug: bimwright-dev
scheme_count: 2
schemes:
- applies_to: BIMwright Feedback API
  name: none
  note: No credential is documented; "Reports without them are anonymous and welcome." The human feedback form uses Cloudflare Turnstile (https://bimwright.dev/privacy).
  type: none
- applies_to: MCP gateways (server <-> Autodesk add-in)
  name: per-session token (local)
  note: '"Loopback TCP for 2022–2024 and Named Pipe for 2025–2027, both authenticated with a per-session token." (https://bimwright.dev/dwg-mcp.md)'
  type: local-token
slug: bimwright-dev-authentication
source_filename: bimwright-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bimwright.dev/feedback.md\nschemes:\n- name: none\n  type: none\n  applies_to: BIMwright Feedback API\n  note: No credential is documented; \"Reports without them are anonymous and welcome.\" The human feedback form uses Cloudflare Turnstile (https://bimwright.dev/privacy).\n- name: per-session token (local)\n  type: local-token\n  applies_to: MCP gateways (server <-> Autodesk add-in)\n  note: '\"Loopback TCP for 2022–2024 and Named Pipe for 2025–2027, both authenticated with a per-session token.\" (https://bimwright.dev/dwg-mcp.md)'\ndocs: https://bimwright.dev/feedback.md\n"
source_yaml_url: https://artifacts.apis.io/bimwright-dev/authentication/bimwright-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- BIM
- CAD
- Autodesk
- Revit
- AutoCAD
- Open Source
- AEC
---
