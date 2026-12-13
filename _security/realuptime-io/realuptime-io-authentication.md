---
anonymous_access: false
api_key_in: []
api_specs:
- filename: realuptime-io-openapi-generated.yml
  format: yaml
  label: RealUptime API
  slug: realuptime-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realuptime-io/openapi/_ae-authored/realuptime-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RealUptime Authentication
name_suffix: Authentication
oauth_flows: []
overview: RealUptime declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RealUptime
provider_slug: realuptime-io
scheme_count: 1
schemes:
- evidence: 'Send it as Authorization: Bearer <api key> on every request to /api/v1, or configure it in your MCP client for mcp.realuptime.io.'
  header: Authorization
  how_to_obtain: From your account's API & MCP access section, generate a key, choosing read-only or read-write permission.
  location: header
  name: Bearer token
  type: http-bearer
slug: realuptime-io-authentication
source_filename: realuptime-io-authentication.yml
source_heading: Authentication Profile
source_url: https://realuptime.io/kb/unusual-api-key-usage-email
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://realuptime.io/kb/unusual-api-key-usage-email\nsources:\n- https://realuptime.io/kb/unusual-api-key-usage-email\n- https://realuptime.io/kb/get-api-key\n- https://realuptime.io/kb/restrict-api-key-to-ip-allowlist\n- https://realuptime.io/kb/turn-on-two-factor-authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send it as Authorization: Bearer <api key> on every request to /api/v1, or configure it in your MCP client for mcp.realuptime.io.'\n  location: header\n  header: Authorization\n  how_to_obtain: From your account's API & MCP access section, generate a key, choosing read-only or read-write permission.\ndocs: https://realuptime.io/kb/unusual-api-key-usage-email\n"
source_yaml_url: https://artifacts.apis.io/realuptime-io/authentication/realuptime-io-authentication.yml
summary_line: 1 scheme
tags:
- Monitoring
- Uptime
- Status Pages
- Error Tracking
- MSP
---
