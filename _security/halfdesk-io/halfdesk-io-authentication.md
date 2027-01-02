---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Halfdesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Halfdesk declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Halfdesk
provider_slug: halfdesk-io
scheme_count: 2
schemes:
- description: The MCP server reaches Halfdesk over a local named pipe (Windows) or Unix socket (macOS, Linux), never a network port, with a token that changes each time Halfdesk starts, kept in a file only the user can read and only while Other agents is on.
  name: local-session-token
  surface: halfdesk-mcp
  type: local-ipc-token
- description: The services catalog the app refreshes from is served without credentials (HTTP 200 on an anonymous GET, 2026-12-25).
  name: anonymous
  surface: https://api.halfdesk.io/v1/services
  type: none
slug: halfdesk-io-authentication
source_filename: halfdesk-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://halfdesk.io/docs/mcp\nschemes:\n- name: local-session-token\n  type: local-ipc-token\n  surface: halfdesk-mcp\n  description: The MCP server reaches Halfdesk over a local named pipe (Windows) or Unix socket (macOS, Linux),\n    never a network port, with a token that changes each time Halfdesk starts, kept in a file only the user can\n    read and only while Other agents is on.\n- name: anonymous\n  type: none\n  surface: https://api.halfdesk.io/v1/services\n  description: The services catalog the app refreshes from is served without credentials (HTTP 200 on an anonymous\n    GET, 2026-12-25).\ndocs: https://halfdesk.io/security\nnote: Third-party service keys live in the system keychain and are never returned by any tool.\n"
source_yaml_url: https://artifacts.apis.io/halfdesk-io/authentication/halfdesk-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Desktop Applications
- MCP
- Open Source
- Workflow Automation
- Developer Tools
- CLI
---
