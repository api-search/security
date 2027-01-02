---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Workers IO Authentication
name_suffix: Authentication
oauth_flows: []
overview: Workers IO declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Workers IO
provider_slug: workers-io
scheme_count: 2
schemes:
- authorization_servers:
  - https://signin.workers.io
  bearer_methods:
  - header
  evidence: https://api.workers.io/.well-known/oauth-protected-resource
  name: mcp-oauth
  provider: WorkOS
  surface: https://api.workers.io/mcp
  type: oauth2
- evidence: https://workers.io/docs/cli
  flow: device-authorization (browser approval of a printed URL and code)
  name: cli-device-login
  surface: wio CLI
  type: oauth2
slug: workers-io-authentication
source_filename: workers-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://workers.io/docs/mcp\ndocs: https://workers.io/docs/mcp\nsummary: Workers IO uses WorkOS for authentication. The MCP server uses an OAuth browser sign-in (no API key); the CLI uses wio login, which prints a URL and a code to approve in the browser and saves the session locally. SSO is supported for teams.\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  surface: https://api.workers.io/mcp\n  authorization_servers:\n  - https://signin.workers.io\n  bearer_methods:\n  - header\n  evidence: https://api.workers.io/.well-known/oauth-protected-resource\n  provider: WorkOS\n- name: cli-device-login\n  type: oauth2\n  flow: device-authorization (browser approval of a printed URL and code)\n  surface: wio CLI\n  evidence: https://workers.io/docs/cli\n"
source_yaml_url: https://artifacts.apis.io/workers-io/authentication/workers-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Deterministic Simulation Testing
- Chaos Engineering
- Reliability
- Testing
- Distributed Systems
- MCP
- CLI
---
