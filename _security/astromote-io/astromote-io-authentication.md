---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Astromote Authentication
name_suffix: Authentication
oauth_flows: []
overview: Astromote declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Astromote
provider_slug: astromote-io
scheme_count: 3
schemes:
- applies_to: astromote MCP server and CLI
  description: Tools need no account, send nothing over the internet and keep no copies (README).
  name: none (local toolkit)
  type: none
- applies_to: astromote-connect
  description: astromote-connect login shows a link and a six-digit code; the person approves in a signed-in browser, picks spaces, and types back a four-digit code. Requests expire after 5 minutes. Keys are generated locally and kept in the system key store (Keychain, Windows sign-in, Secret Service) or a --key-file.
  name: Stratus Connect device approval
  type: device-pairing
- applies_to: Astromote app (Cloud, Link, Stratus, AI)
  description: Free account with a passkey, Google, GitHub or an email link.
  name: Astromote account sign-in
  type: interactive
slug: astromote-io-authentication
source_filename: astromote-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://astromote.io/documentation/connect-agent/\n- https://astromote.io/documentation/account/\n- https://github.com/astromote/astromote/blob/main/README.md\ndocs: https://astromote.io/documentation/connect-agent/\nschemes:\n- name: none (local toolkit)\n  type: none\n  applies_to: astromote MCP server and CLI\n  description: Tools need no account, send nothing over the internet and keep no copies (README).\n- name: Stratus Connect device approval\n  type: device-pairing\n  applies_to: astromote-connect\n  description: astromote-connect login shows a link and a six-digit code; the person approves in a signed-in browser, picks spaces, and types back a four-digit code. Requests expire after 5 minutes. Keys are generated locally and kept in the system key store (Keychain, Windows sign-in, Secret Service) or a --key-file.\n- name: Astromote account sign-in\n  type: interactive\n  applies_to: Astromote app (Cloud, Link, Stratus,\
  \ AI)\n  description: Free account with a passkey, Google, GitHub or an email link.\nnote: No public HTTP API, OAuth scopes or API keys are documented.\n"
source_yaml_url: https://artifacts.apis.io/astromote-io/authentication/astromote-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Productivity
- PDF
- MCP
- Developer Tools
- Privacy
- Collaboration
- CLI
---
