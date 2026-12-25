---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: NYClaw Authentication
name_suffix: Authentication
oauth_flows: []
overview: NYClaw declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: NYClaw
provider_slug: nyclaw-io
scheme_count: 2
schemes:
- applies_to: LegalAIMCP remote MCP server (https://legalaimcp.com/api/mcp)
  evidence: Free · read-only · no API key · no account
  name: none
  note: Claude connector setup says to "Choose No sign in when prompted".
  type: none
- applies_to: mainstreet-mcp local kits
  evidence: 'With Node.js and npm installed, this command starts the local MCP server:'
  name: none (local stdio)
  note: Runs locally via npx; no credential is documented.
  source: https://nyclaw.io/ai-workflows
  type: none
slug: nyclaw-io-authentication
source_filename: nyclaw-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: NYClaw authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://legalaimcp.com/mcp\ndocs: https://legalaimcp.com/mcp\nschemes:\n- name: none\n  type: none\n  applies_to: LegalAIMCP remote MCP server (https://legalaimcp.com/api/mcp)\n  evidence: Free · read-only · no API key · no account\n  note: Claude connector setup says to \"Choose No sign in when prompted\".\n- name: none (local stdio)\n  type: none\n  applies_to: mainstreet-mcp local kits\n  evidence: 'With Node.js and npm installed, this command starts the local MCP server:'\n  source: https://nyclaw.io/ai-workflows\n  note: Runs locally via npx; no credential is documented.\n"
source_yaml_url: https://artifacts.apis.io/nyclaw-io/authentication/nyclaw-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Workflow Automation
- Consulting
- Small Business
- MCP
---
