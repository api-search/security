---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Coop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coop declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Coop
provider_slug: coopwork-ai
scheme_count: 4
schemes:
- description: Connectors are added with authentication "None"; the server answers initialize and tools/list anonymously.
  name: connector-none
  surface: MCP https://coopwork.ai/mcp
  type: none
- description: Each person joins a project with a personal code (format coop-xxxx) passed to the join tool; join returns a chat code (the same code with ~ and four letters) that the other tools take. Codes can be regenerated from the Team tab if they leak.
  in: tool-argument
  name: project-join-code
  surface: MCP
  type: apiKey
- description: 'Optional: a gateway calling the MCP for its users sends X-Coop-Client-Key; an unknown key gets a 401.'
  header: X-Coop-Client-Key
  in: header
  name: gateway-client-key
  source: https://github.com/coopwork-ai/coop/compare/v0.3.1...v0.4.0
  surface: MCP (self-hosted, v0.4.0)
  type: apiKey
- description: You sign in with your email and a one-time code.
  name: email-one-time-code
  source: https://coopwork.ai/en/legal
  surface: web panel
  type: other
slug: coopwork-ai-authentication
source_filename: coopwork-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://coopwork.ai/en/connect\ndocs: https://coopwork.ai/en/connect\nschemes:\n- name: connector-none\n  type: none\n  surface: MCP https://coopwork.ai/mcp\n  description: Connectors are added with authentication \"None\"; the server answers initialize and tools/list anonymously.\n- name: project-join-code\n  type: apiKey\n  in: tool-argument\n  surface: MCP\n  description: Each person joins a project with a personal code (format coop-xxxx) passed to the join tool; join returns a chat code (the same code with ~ and four letters) that the other tools take. Codes can be regenerated from the Team tab if they leak.\n- name: gateway-client-key\n  type: apiKey\n  in: header\n  header: X-Coop-Client-Key\n  surface: MCP (self-hosted, v0.4.0)\n  description: 'Optional: a gateway calling the MCP for its users sends X-Coop-Client-Key; an unknown key gets a 401.'\n  source: https://github.com/coopwork-ai/coop/compare/v0.3.1...v0.4.0\n\
  - name: email-one-time-code\n  type: other\n  surface: web panel\n  description: You sign in with your email and a one-time code.\n  source: https://coopwork.ai/en/legal\n"
source_yaml_url: https://artifacts.apis.io/coopwork-ai/authentication/coopwork-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- MCP
- AI Agents
- Collaboration
- Developer Tools
- Virtual Office
- Open Source
---
