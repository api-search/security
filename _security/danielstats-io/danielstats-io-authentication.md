---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MapleStats MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: MapleStats MCP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MapleStats MCP
provider_slug: danielstats-io
scheme_count: 2
schemes:
- applies_to: https://mcp.maplestats.danielstats.io/mcp
  description: The hosted MCP endpoint needs no account, token or API key; Copilot Studio setup says "For authentication, choose None".
  name: none
  type: none
- description: Some optional upstream modules need a key set by whoever runs the server (e.g. FRED_API_KEY, now removed); end users never send credentials.
  name: operator-keys
  type: environment
slug: danielstats-io-authentication
source_filename: danielstats-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://maplestats.danielstats.io/connect.html\n- https://maplestats.danielstats.io/faq.html\ndocs: https://maplestats.danielstats.io/connect.html\nschemes:\n- name: none\n  type: none\n  description: The hosted MCP endpoint needs no account, token or API key; Copilot Studio setup says \"For authentication,\n    choose None\".\n  applies_to: https://mcp.maplestats.danielstats.io/mcp\n- name: operator-keys\n  type: environment\n  description: Some optional upstream modules need a key set by whoever runs the server (e.g. FRED_API_KEY, now\n    removed); end users never send credentials.\nsummary: Anonymous. Verified by an anonymous MCP initialize + tools/list that returned 200 on 2026-12-24; the MCP\n  host serves no OAuth discovery documents (404).\n"
source_yaml_url: https://artifacts.apis.io/danielstats-io/authentication/danielstats-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Open Data
- Statistics
- Canada
- Government Data
- Economics
- AI Agents
---
