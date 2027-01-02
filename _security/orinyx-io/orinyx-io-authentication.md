---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Orinyx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orinyx declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Orinyx
provider_slug: orinyx-io
scheme_count: 3
schemes:
- applies_to: https://orinyx-mcp.fly.dev/mcp
  authorization_servers:
  - https://orinyx-api.fly.dev/
  bearer_methods:
  - header
  client_registration: dynamic (Orinyx does not issue client IDs or client secrets)
  evidence: probed 401 WWW-Authenticate Bearer error="invalid_token" on 2026-12-25
  name: Hosted connector OAuth
  resource_metadata: https://orinyx-mcp.fly.dev/.well-known/oauth-protected-resource/mcp
  scopes:
  - verify:read
  - verify:write
  - benchmark:read
  - benchmark:write
  - arena:read
  - arena:write
  type: oauth2
- flow: authorization code via external browser and one-time IPv4 loopback listener
  name: CLI login
  note: Credentials kept only in macOS Keychain or Linux Secret Service; login never grants exam scopes.
  type: oauth2
- in: environment
  key_prefix: ork_live_
  name: ORINYX_API_KEY
  note: API access with a key is a paid product and is not available yet; existing key holders use it for CI and the GitHub Action.
  type: apiKey
slug: orinyx-io-authentication
source_filename: orinyx-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://orinyx.io/docs/tools\ndocs: https://orinyx.io/docs/claude-code\nsummary: The hosted connector uses OAuth 2.0 bearer tokens advertised through RFC 9728 protected-resource metadata, with clients registering themselves; the CLI signs in through a browser loopback flow; headless CI uses an ork_live_ API key in ORINYX_API_KEY, which is a paid product not yet open.\nschemes:\n- type: oauth2\n  name: Hosted connector OAuth\n  applies_to: https://orinyx-mcp.fly.dev/mcp\n  bearer_methods: [header]\n  resource_metadata: https://orinyx-mcp.fly.dev/.well-known/oauth-protected-resource/mcp\n  authorization_servers: [https://orinyx-api.fly.dev/]\n  scopes: [verify:read, verify:write, benchmark:read, benchmark:write, arena:read, arena:write]\n  client_registration: dynamic (Orinyx does not issue client IDs or client secrets)\n  evidence: probed 401 WWW-Authenticate Bearer error=\"invalid_token\" on 2026-12-25\n- type: oauth2\n  name:\
  \ CLI login\n  flow: authorization code via external browser and one-time IPv4 loopback listener\n  note: Credentials kept only in macOS Keychain or Linux Secret Service; login never grants exam scopes.\n- type: apiKey\n  name: ORINYX_API_KEY\n  in: environment\n  key_prefix: ork_live_\n  note: 'API access with a key is a paid product and is not available yet; existing key holders use it for CI and the GitHub Action.'\n"
source_yaml_url: https://artifacts.apis.io/orinyx-io/authentication/orinyx-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Healthcare
- Artificial Intelligence
- MCP
- AI Safety
- Medication Safety
- FDA
- Verification
- Open Source
---
