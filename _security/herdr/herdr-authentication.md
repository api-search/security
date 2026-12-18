---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Herdr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Herdr declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Herdr
provider_slug: herdr
scheme_count: 3
schemes:
- description: No API keys or tokens. Clients connect to a local Unix domain socket (named pipe on Windows) at ~/.config/herdr/herdr.sock or ~/.config/herdr/sessions/<name>/herdr.sock; access is governed by the operating-system account.
  type: local-socket
- description: On Windows an elevated server only accepts administrator clients by default; [server] allow_unelevated_clients = true or --allow-unelevated-clients lets ordinary processes of the same account connect; "other accounts remain excluded."
  source: https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/windows-beta.mdx
  type: os-account
- description: Remote machines are reached over the user's own OpenSSH access; herdr machine reconnect handles SSH authentication.
  source: https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/connecting-machines.mdx
  type: ssh
slug: herdr-authentication
source_filename: herdr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/socket-api.mdx\ndocs: https://herdr.dev/tui/docs/socket-api/#socket-paths\nschemes:\n- type: local-socket\n  description: No API keys or tokens. Clients connect to a local Unix domain socket (named pipe on Windows) at ~/.config/herdr/herdr.sock or ~/.config/herdr/sessions/<name>/herdr.sock; access is governed by the operating-system account.\n- type: os-account\n  description: 'On Windows an elevated server only accepts administrator clients by default; [server] allow_unelevated_clients = true or --allow-unelevated-clients lets ordinary processes of the same account connect; \"other accounts remain excluded.\"'\n  source: https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/windows-beta.mdx\n- type: ssh\n  description: Remote machines are reached over the user's own OpenSSH access; herdr machine reconnect\
  \ handles SSH authentication.\n  source: https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/connecting-machines.mdx\n"
source_yaml_url: https://artifacts.apis.io/herdr/authentication/herdr-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Coding Agents
- Developer Tools
- Terminal
- Workspace Manager
- CLI
- Agent Orchestration
- Y Combinator
---
