---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aktiebok-io-openapi-generated.yml
  format: yaml
  label: aktiebok.io Register Export API
  slug: aktiebok-io-export
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aktiebok-io/openapi/_ae-authored/aktiebok-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: aktiebok.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: aktiebok.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: aktiebok.io
provider_slug: aktiebok-io
scheme_count: 2
schemes:
- authorization_servers:
  - https://atuionrktjpjzosyyrtd.supabase.co/auth/v1
  description: An AI app adding the connector is sent to aktiebok.io to sign in and approve it, choosing what it may do (read only, can draft, full access). Protected resource metadata (RFC 9728) names the authorization server.
  name: AI app sign-in
  resource: https://api.aktiebok.io/functions/v1/mcp
  type: oauth2
- description: Created under Your AI, Tokens; shown once; can be limited to one company or a domain (then read-only); ends twelve months after last use and at the latest two years after creation; revocable at once.
  name: Token
  prefix: aktiebok_
  scheme: bearer
  type: http
slug: aktiebok-io-authentication
source_filename: aktiebok-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aktiebok.io/docs/api\n- https://aktiebok.io/docs\n- https://api.aktiebok.io/functions/v1/mcp/.well-known/oauth-protected-resource\ndocs: https://aktiebok.io/docs/api#tokens\nschemes:\n- type: oauth2\n  name: AI app sign-in\n  description: An AI app adding the connector is sent to aktiebok.io to sign in and approve it, choosing what it may do (read only, can draft, full access). Protected resource metadata (RFC 9728) names\n    the authorization server.\n  authorization_servers:\n  - https://atuionrktjpjzosyyrtd.supabase.co/auth/v1\n  resource: https://api.aktiebok.io/functions/v1/mcp\n- type: http\n  scheme: bearer\n  name: Token\n  prefix: aktiebok_\n  description: Created under Your AI, Tokens; shown once; can be limited to one company or a domain (then read-only); ends twelve months after last use and at the latest two years after creation; revocable\n    at once.\naccess_levels:\n- Read only\n- Can draft\n- Full\
  \ access\n"
source_yaml_url: https://artifacts.apis.io/aktiebok-io/authentication/aktiebok-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cap Table
- Share Register
- Equity Management
- MCP
- Sweden
- Corporate Governance
- Legal
---
