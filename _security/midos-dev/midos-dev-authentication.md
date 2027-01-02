---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MidOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: MidOS declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MidOS
provider_slug: midos-dev
scheme_count: 1
schemes:
- applies_to: hosted MCP endpoint https://midos.dev/mcp (Dev/Ops access per PyPI description)
  format: Bearer midos_your_key_here
  in: header
  name: Authorization
  note: The free tier needs no API key; keys are obtained at midos.dev/pricing (not readable, bot challenge). Self-hosted servers mint keys with "midos-mcp keys generate --name <name> --tier dev" (tiers dev, pro, admin). Key prefix midos_ (examples midos_your_key_here, midos_sk_abc). Invalid or expired keys silently fall back to the Dev tier.
  optional: true
  scheme: bearer
  type: http
slug: midos-dev-authentication
source_filename: midos-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://pypi.org/project/midos-mcp/\ndocs: https://github.com/MidOSresearch/midos\nschemes:\n- type: http\n  scheme: bearer\n  in: header\n  name: Authorization\n  format: 'Bearer midos_your_key_here'\n  applies_to: hosted MCP endpoint https://midos.dev/mcp (Dev/Ops access per PyPI description)\n  optional: true\n  note: 'The free tier needs no API key; keys are obtained at midos.dev/pricing (not readable, bot challenge). Self-hosted servers mint keys with \"midos-mcp keys generate --name <name> --tier dev\" (tiers dev, pro, admin). Key prefix midos_ (examples midos_your_key_here, midos_sk_abc). Invalid or expired keys silently fall back to the Dev tier.'\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/midos-dev/authentication/midos-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Agents
- Knowledge Base
- Semantic Search
- Skill Packs
- Developer Tools
- Open Source
---
