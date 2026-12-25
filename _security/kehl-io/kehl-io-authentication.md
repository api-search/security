---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NestWeaver Authentication
name_suffix: Authentication
oauth_flows: []
overview: NestWeaver declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: NestWeaver
provider_slug: kehl-io
scheme_count: 2
schemes:
- description: Local CLI, daemon (gRPC over a Unix domain socket) and stdio MCP server need no credentials.
  name: local
  type: none
- authorization: '[authz.rules] / [authz.project_rules] restrict callers to granted repositories/projects; vault content is administrator-only; /metrics requires the admin token when rules are active (12.4.4+).'
  description: '"The server authenticates clients with a bearer token supplied via --auth-token (server) and --token / the connect flow (client)." TLS is mandatory for grpcs://.'
  name: server-bearer
  scheme: bearer
  type: http
slug: kehl-io-authentication
source_filename: kehl-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.nestweaver.kehl.io/guides/server-mode/\ndocs: https://docs.nestweaver.kehl.io/guides/server-mode/\nschemes:\n- name: local\n  type: none\n  description: Local CLI, daemon (gRPC over a Unix domain socket) and stdio MCP server need no credentials.\n- name: server-bearer\n  type: http\n  scheme: bearer\n  description: '\"The server authenticates clients with a bearer token supplied via --auth-token (server) and --token\n    / the connect flow (client).\" TLS is mandatory for grpcs://.'\n  authorization: '[authz.rules] / [authz.project_rules] restrict callers to granted repositories/projects; vault\n    content is administrator-only; /metrics requires the admin token when rules are active (12.4.4+).'\n"
source_yaml_url: https://artifacts.apis.io/kehl-io/authentication/kehl-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Code Intelligence
- Knowledge Graph
- AI Agents
- MCP
- Developer Tools
- Open Source
- CLI
---
