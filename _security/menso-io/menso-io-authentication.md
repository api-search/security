---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Menso Authentication
name_suffix: Authentication
oauth_flows: []
overview: Menso declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Menso
provider_slug: menso-io
scheme_count: 2
schemes:
- authorization_servers:
  - https://xtedpuoxhwombjiukwmk.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  description: Claude, Claude Code, Codex and Grok connect with Menso sign-in and need no key ("Sign in and choose Allow"). The protected-resource metadata names the authorization server.
  metadata_url: https://api.menso.io/.well-known/oauth-protected-resource
  name: Menso sign-in
  resource: https://api.menso.io/mcp
  type: oauth2
- description: Scripts, CI and other clients use an API key created in Settings (Create API key). Menso shows it once and stores only a fingerprint; each account has one key, revocable at any time. A key can start tests and read the account's results; it cannot change the plan or payment details, and cannot create or revoke keys.
  env_var: MENSO_API_KEY
  format: Bearer <Menso API key>
  header: Authorization
  in: header
  key_prefix: menso_sk_
  name: Menso API key
  scheme: bearer
  type: http
slug: menso-io-authentication
source_filename: menso-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://menso.io/docs/mcp\n- https://api.menso.io/.well-known/oauth-protected-resource\nname: Menso authentication\ndocs: https://menso.io/docs/mcp\nschemes:\n- type: oauth2\n  name: Menso sign-in\n  description: 'Claude, Claude Code, Codex and Grok connect with Menso sign-in and need no key (\"Sign in and choose Allow\"). The protected-resource metadata names the authorization server.'\n  authorization_servers:\n  - https://xtedpuoxhwombjiukwmk.supabase.co/auth/v1\n  resource: https://api.menso.io/mcp\n  bearer_methods_supported: [header]\n  metadata_url: https://api.menso.io/.well-known/oauth-protected-resource\n- type: http\n  scheme: bearer\n  name: Menso API key\n  in: header\n  header: Authorization\n  format: Bearer <Menso API key>\n  key_prefix: menso_sk_\n  env_var: MENSO_API_KEY\n  description: Scripts, CI and other clients use an API key created in Settings (Create API key). Menso shows it once and stores only\
  \ a fingerprint; each account has one key, revocable at any time. A key can start tests and read the account's results; it cannot change the plan or payment details, and cannot create or revoke keys.\n"
source_yaml_url: https://artifacts.apis.io/menso-io/authentication/menso-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Usability Testing
- User Testing
- UX
- MCP
- Agents
- Testing
- CLI
---
