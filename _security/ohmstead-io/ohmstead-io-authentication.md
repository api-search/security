---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ohmstead Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ohmstead declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ohmstead
provider_slug: ohmstead-io
scheme_count: 2
schemes:
- description: Sign in with the account email and the 6-digit code it sends (npx -y ohmstead login --desktop). The session refreshes itself and is kept in ~/.ohmstead/. Tools run under the account permissions, the same as the app.
  docs: https://ohmstead.io/docs/mcp/
  name: ohmstead-account
  surface: Ohmstead MCP server / desktop app
  type: email-one-time-code
- description: 'Sign in with POST /api/login {"username","password"}. It returns a token; send it as Authorization: Bearer <token>. The browser uses a cookie instead. Roles: viewer, operator, admin.'
  docs: https://github.com/ohmsteadhq/cowpoke#rest-api
  name: cowpoke-bearer
  scheme: bearer
  surface: Cowpoke self-hosted REST API
  type: http
slug: ohmstead-io-authentication
source_filename: ohmstead-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Ohmstead authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://ohmstead.io/docs/mcp/ ; https://github.com/ohmsteadhq/cowpoke/blob/HEAD/README.md\nschemes:\n- name: ohmstead-account\n  surface: Ohmstead MCP server / desktop app\n  type: email-one-time-code\n  description: Sign in with the account email and the 6-digit code it sends (npx -y ohmstead login --desktop). The session\n    refreshes itself and is kept in ~/.ohmstead/. Tools run under the account permissions, the same as the app.\n  docs: https://ohmstead.io/docs/mcp/\n- name: cowpoke-bearer\n  surface: Cowpoke self-hosted REST API\n  type: http\n  scheme: bearer\n  description: 'Sign in with POST /api/login {\"username\",\"password\"}. It returns a token; send it as Authorization: Bearer\n    <token>. The browser uses a cookie instead. Roles: viewer, operator, admin.'\n  docs: https://github.com/ohmsteadhq/cowpoke#rest-api\n"
source_yaml_url: https://artifacts.apis.io/ohmstead-io/authentication/ohmstead-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Electrical CAD
- Wiring Diagrams
- MCP
- Industrial Automation
- Engineering Software
- Simulation
- PLC
---
