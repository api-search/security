---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Prufi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prufi secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Prufi
provider_slug: prufi-io
scheme_count: 1
schemes:
- applies_to:
  - https://prufi.io/api/mcp
  description: Keys start with prufi_live_. Only a SHA-256 hash is stored. Revoke in Settings → Developers.
  format: 'Authorization: Bearer prufi_live_…'
  header: Authorization
  in: header
  key_prefix: prufi_live_
  name: prufiApiKey
  provisioning: Create a key in Settings → Developers and copy it once.
  scheme: bearer
  scope_binding: A key is bound to one creator. Agents see that creator’s Drops and Discover — never another account.
  type: http
  unauthenticated_access: A browser GET without a key returns public discovery JSON. Tool calls need Bearer.
slug: prufi-io-authentication
source_filename: prufi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://prufi.io/mcp\ndocs: https://prufi.io/mcp\nsummary:\n  types:\n  - http\nschemes:\n- name: prufiApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer prufi_live_…'\n  key_prefix: prufi_live_\n  description: 'Keys start with prufi_live_. Only a SHA-256 hash is stored. Revoke in Settings → Developers.'\n  provisioning: Create a key in Settings → Developers and copy it once.\n  scope_binding: A key is bound to one creator. Agents see that creator’s Drops and Discover — never another account.\n  applies_to:\n  - https://prufi.io/api/mcp\n  unauthenticated_access: A browser GET without a key returns public discovery JSON. Tool calls need Bearer.\noauth: false\nnote: No OAuth, scopes or test-mode keys are documented. Only a live key prefix (prufi_live_) is published. The MCP server is the only documented programmatic surface; there is no OpenAPI.\n"
source_yaml_url: https://artifacts.apis.io/prufi-io/authentication/prufi-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Instagram
- Direct Messaging
- Creator Economy
- Marketing Automation
- Social Media
- MCP
---
