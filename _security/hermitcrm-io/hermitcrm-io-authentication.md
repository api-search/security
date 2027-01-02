---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Hermit CRM Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hermit CRM declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Hermit CRM
provider_slug: hermitcrm-io
scheme_count: 2
schemes:
- note: local process; data folder chosen with --data or HERMITCRM_DATA
  surface: MCP (stdio) and CLI
  type: none
- note: no password; --host 0.0.0.0 exposes it on the LAN, docs advise a trusted or private network
  surface: local web app (hermitcrm serve, 127.0.0.1:8765)
  type: none
slug: hermitcrm-io-authentication
source_filename: hermitcrm-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://hermitcrm.io/docs/#ai-agents-connecting-over-mcp\n- https://hermitcrm.io/docs/#settings\nsummary: No authentication. The MCP server is a local stdio process started by the client; the web app binds 127.0.0.1\n  and \"Hermit CRM has no password, so anyone who can reach the port can read and write the CRM\".\ndocs: https://hermitcrm.io/docs/#settings\nschemes:\n- type: none\n  surface: MCP (stdio) and CLI\n  note: local process; data folder chosen with --data or HERMITCRM_DATA\n- type: none\n  surface: local web app (hermitcrm serve, 127.0.0.1:8765)\n  note: no password; --host 0.0.0.0 exposes it on the LAN, docs advise a trusted or private network\n"
source_yaml_url: https://artifacts.apis.io/hermitcrm-io/authentication/hermitcrm-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CRM
- Local-First
- Open Source
- MCP
- CLI
- Sales
- AI Agents
---
