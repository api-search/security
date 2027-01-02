---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jikida-io-openapi-generated.yml
  format: yaml
  label: Jikida.io REST API
  slug: jikida-io-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jikida-io/openapi/_ae-authored/jikida-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Jikida.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jikida.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Jikida.io
provider_slug: jikida-io
scheme_count: 2
schemes:
- format: Bearer $JIKIDA_TOKEN
  header: Authorization
  in: header
  key_prefix: jk_live_
  name: Jikida API token
  note: 'Docs: "Bearer token from the Developer page, rate-limited per IP and per account." The same token drives the SDKs, the MCP server and the CLI: one credential, everywhere.'
  obtain: https://app.jikida.io/developer
  scheme: bearer
  type: http
- name: MCP browser sign-in
  note: 'MCP server: "No token to paste, the first tool that needs your account opens the Jikida sign-in in your browser, approve once and you are connected." Implemented against app.jikida.io /link/start and /link/poll per the published source (not called).'
  type: device-link
slug: jikida-io-authentication
source_filename: jikida-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://jikida.io/docs\n- https://mcp.jikida.io/\n- https://jikida.io/security-mcp-server\ndocs: https://jikida.io/docs\nschemes:\n- type: http\n  scheme: bearer\n  name: Jikida API token\n  in: header\n  header: Authorization\n  format: Bearer $JIKIDA_TOKEN\n  key_prefix: jk_live_\n  obtain: https://app.jikida.io/developer\n  note: 'Docs: \"Bearer token from the Developer page, rate-limited per IP and per account.\" The same token drives the SDKs, the MCP server and the CLI: one credential, everywhere.'\n- type: device-link\n  name: MCP browser sign-in\n  note: 'MCP server: \"No token to paste, the first tool that needs your account opens the Jikida sign-in in your browser, approve once and you are connected.\" Implemented against app.jikida.io /link/start and /link/poll per the published source (not called).'\nkeyless: run_pentest, guard_code, check_headers and check_s3_bucket work with no token (IP-limited).\nenv_vars:\n\
  - JIKIDA_TOKEN\n- JIKIDA_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/jikida-io/authentication/jikida-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Web Application Firewall
- Penetration Testing
- Vulnerability Scanning
- Uptime Monitoring
- MCP
- Developer Tools
- Bot Protection
- Secrets Detection
---
