---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Curatively Authentication
name_suffix: Authentication
oauth_flows: []
overview: Curatively declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Curatively
provider_slug: curatively-io
scheme_count: 2
schemes:
- applies_to: https://curatively.io/api/mcp
  authorization_servers:
  - https://nnerpkgryyrgcetprtvf.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  evidence: https://curatively.io/.well-known/oauth-protected-resource
  name: oauth2
  scopes:
  - openid
  - email
  type: oauth2
- applies_to: curatively-mcp (local stdio package)
  description: Run npx -y curatively-mcp login; it prints a short code and a link to approve on a signed-in device (curatively.io/pair or Account in the app). The code lasts five minutes; --email uses an email code. Session stored in ~/.curatively/credentials.json; npx -y curatively-mcp logout revokes it.
  evidence: https://curatively.io/mcp
  name: device-pairing
  type: other
slug: curatively-io-authentication
source_filename: curatively-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://curatively.io/.well-known/oauth-protected-resource\n- https://curatively.io/mcp\ndocs: https://curatively.io/mcp\nsummary: The remote MCP server is an OAuth 2.0 protected resource (RFC 9728 metadata served) whose authorization server is Curatively's Supabase Auth instance; users sign in with their Curatively account. The local npm server signs in with a device-pairing code instead.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://curatively.io/api/mcp\n  authorization_servers:\n  - https://nnerpkgryyrgcetprtvf.supabase.co/auth/v1\n  bearer_methods_supported: [header]\n  scopes: [openid, email]\n  evidence: https://curatively.io/.well-known/oauth-protected-resource\n- name: device-pairing\n  type: other\n  applies_to: curatively-mcp (local stdio package)\n  description: 'Run npx -y curatively-mcp login; it prints a short code and a link to approve on a signed-in device (curatively.io/pair or Account\
  \ in the app). The code lasts five minutes; --email uses an email code. Session stored in ~/.curatively/credentials.json; npx -y curatively-mcp logout revokes it.'\n  evidence: https://curatively.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/curatively-io/authentication/curatively-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Design Inspiration
- Moodboards
- Visual Bookmarks
- MCP
- Artificial Intelligence
- Productivity
---
