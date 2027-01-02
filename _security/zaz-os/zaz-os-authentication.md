---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Zaz OS Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zaz OS declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Zaz OS
provider_slug: zaz-os
scheme_count: 3
schemes:
- applies_to: MCP (Claude, ChatGPT, Cowork connectors)
  evidence: In Claude or ChatGPT, you add the OS as a connector and sign in with your company account.
  name: company-login-connector
  note: The page says "company login"; it does not name the OAuth flow, so the type is inferred from the connector sign-in pattern.
  type: oauth2
- applies_to: MCP (Cursor, Codex and other tools)
  evidence: In Cursor and other tools, you use a personal token.
  name: personal-token
  revocation: Under "MCP access" in your profile, you see everything that can reach your account through AI and revoke it in one click.
  type: http-bearer-or-token
- applies_to: API for systems without AI
  evidence: keyed api for other systems · signed notifications
  name: api-key
  note: Header name and key format are not published.
  type: apiKey
slug: zaz-os-authentication
source_filename: zaz-os-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.zazos.com/en/agents\ndocs: https://www.zazos.com/en/agents\nsummary: No API reference is public. The Agents & MCP page describes how outside clients authenticate to a company's Zaz OS instance.\nschemes:\n- name: company-login-connector\n  type: oauth2\n  applies_to: MCP (Claude, ChatGPT, Cowork connectors)\n  evidence: 'In Claude or ChatGPT, you add the OS as a connector and sign in with your company account.'\n  note: The page says \"company login\"; it does not name the OAuth flow, so the type is inferred from the connector sign-in pattern.\n- name: personal-token\n  type: http-bearer-or-token\n  applies_to: MCP (Cursor, Codex and other tools)\n  evidence: 'In Cursor and other tools, you use a personal token.'\n  revocation: 'Under \"MCP access\" in your profile, you see everything that can reach your account through AI and revoke it in one click.'\n- name: api-key\n  type: apiKey\n  applies_to: API for systems\
  \ without AI\n  evidence: 'keyed api for other systems · signed notifications'\n  note: Header name and key format are not published.\n"
source_yaml_url: https://artifacts.apis.io/zaz-os/authentication/zaz-os-authentication.yml
summary_line: 3 schemes
tags:
- Software-as-a-Service
- Operating System
- Human Resources
- Finance
- Artificial Intelligence
- App Store
- MCP
- Brazil
- No-Code
---
