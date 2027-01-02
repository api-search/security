---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: winfunc Authentication
name_suffix: Authentication
oauth_flows: []
overview: winfunc declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: winfunc
provider_slug: winfunc
scheme_count: 2
schemes:
- in: cli-flag
  issued_at: https://app.winfunc.com
  name: winfunc API key
  note: Generate a key in the winfunc app. Keys are stored only as SHA-256 hashes and can be revoked at any time.
  parameter: --key
  surface: Winfunc MCP -> https://api.winfunc.com
  type: apiKey
- name: GitHub sign-in (web app)
  note: 'Docs: "Sign in with GitHub ... Access is currently invite-only." (https://winfunc.com/docs)'
  surface: https://app.winfunc.com
  type: oauth2-login
slug: winfunc-authentication
source_filename: winfunc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: winfunc authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://winfunc.com/products/mcp\ndocs: https://winfunc.com/products/mcp#setup\nsummary: The only documented programmatic surface (Winfunc MCP) authenticates to https://api.winfunc.com with an API key created in the winfunc app (https://app.winfunc.com), passed to the local server\n  with --key. The web app signs in with GitHub and is invite-only.\nschemes:\n- name: winfunc API key\n  type: apiKey\n  in: cli-flag\n  parameter: --key\n  issued_at: https://app.winfunc.com\n  surface: Winfunc MCP -> https://api.winfunc.com\n  note: Generate a key in the winfunc app. Keys are stored only as SHA-256 hashes and can be revoked at any time.\n- name: GitHub sign-in (web app)\n  type: oauth2-login\n  surface: https://app.winfunc.com\n  note: 'Docs: \"Sign in with GitHub ... Access is currently invite-only.\" (https://winfunc.com/docs)'\n"
source_yaml_url: https://artifacts.apis.io/winfunc/authentication/winfunc-authentication.yml
summary_line: 2 schemes
tags:
- AI Security
- Autonomous Pentesting
- Vulnerability Management
- Application Security
- SAST
- Software Composition Analysis
- MCP
- Code Review
---
