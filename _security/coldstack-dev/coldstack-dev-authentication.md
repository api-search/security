---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: ColdStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: ColdStack declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ColdStack
provider_slug: coldstack-dev
scheme_count: 2
schemes:
- applies_to: ColdData MCP (https://data.coldstack.dev/mcp)
  evidence: initialize and tools/list answered HTTP 200 with no credential on 2026-12-24
  name: anonymous
  type: none
- applies_to: ColdMemory local MCP server / CLI scopes
  description: Every scope other than private requires --trust-key SCOPE=PUBKEY; --local-unsigned is allowed only for the private scope with no trust keys.
  evidence: https://coldstack.dev/docs
  name: ed25519-trust-key
  type: signature
slug: coldstack-dev-authentication
source_filename: coldstack-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://data.coldstack.dev/mcp (anonymous initialize + tools/list, HTTP 200, 2026-12-24); https://coldstack.dev/docs (Security and .cold contract)\nname: ColdStack authentication\ndocs: https://coldstack.dev/docs\nschemes:\n- name: anonymous\n  type: none\n  applies_to: ColdData MCP (https://data.coldstack.dev/mcp)\n  evidence: initialize and tools/list answered HTTP 200 with no credential on 2026-12-24\n- name: ed25519-trust-key\n  type: signature\n  applies_to: ColdMemory local MCP server / CLI scopes\n  description: Every scope other than private requires --trust-key SCOPE=PUBKEY; --local-unsigned is allowed only for the private scope with no trust keys.\n  evidence: https://coldstack.dev/docs\n"
source_yaml_url: https://artifacts.apis.io/coldstack-dev/authentication/coldstack-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Memory
- MCP
- AI Agents
- Developer Tools
- Datasets
- API Pricing
- Open Source
---
