---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Flatbread Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flatbread declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Flatbread
provider_slug: flatbread-io
scheme_count: 3
schemes:
- description: '`flatbread login` prints a page on https://flatbread.io and a short code, then waits; a person opens it, signs in and checks the code matches. A device token is stored in ~/.flatbread/token.json; the server keeps only a hash.'
  interactive: true
  name: cli-device-sign-in
  type: device-code (browser approval)
- cookie: fb_session
  description: Set at sign-in, HttpOnly per the policy ("scripts on the page cannot read it"), 30 days, renewed while used. Accounts by email+password (Supabase Auth) or Continue with Google / GitHub.
  name: site-session
  type: cookie
- description: Public and unlisted run capsules (GET https://flatbread.io/api/runs/<id>/capsule) and search of public runs need no sign-in.
  name: anonymous
  type: none
slug: flatbread-io-authentication
source_filename: flatbread-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://flatbread.io/install.md\n- https://flatbread.io/privacy\ndocs: https://flatbread.io/privacy\nschemes:\n- name: cli-device-sign-in\n  type: device-code (browser approval)\n  description: '`flatbread login` prints a page on https://flatbread.io and a short code, then waits; a person opens\n    it, signs in and checks the code matches. A device token is stored in ~/.flatbread/token.json; the server keeps\n    only a hash.'\n  interactive: true\n- name: site-session\n  type: cookie\n  cookie: fb_session\n  description: Set at sign-in, HttpOnly per the policy (\"scripts on the page cannot read it\"), 30 days, renewed\n    while used. Accounts by email+password (Supabase Auth) or Continue with Google / GitHub.\n- name: anonymous\n  type: none\n  description: Public and unlisted run capsules (GET https://flatbread.io/api/runs/<id>/capsule) and search of public\n    runs need no sign-in.\nsummary: No API keys. Read access\
  \ to public runs is anonymous; the CLI signs in with a person-approved device code.\n"
source_yaml_url: https://artifacts.apis.io/flatbread-io/authentication/flatbread-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Coding Agents
- Developer Tools
- MCP
- CLI
- Session Sharing
- Redaction
---
