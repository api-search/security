---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CG3 Authentication
name_suffix: Authentication
oauth_flows: []
overview: CG3 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CG3
provider_slug: cg3-io
scheme_count: 2
schemes:
- description: 'Authorization: Bearer YOUR_API_KEY (or JWT access token from OAuth)'
  key_source: API key available on the prior.cg3.io account page
  scheme: bearer
  type: http
- description: OAuth 2.1 for MCP clients and `prior login`; sign-in via GitHub or Google.
  discovery: https://api.cg3.io/.well-known/oauth-authorization-server
  discovery_status: unreachable (NXDOMAIN, 2026-12-24)
  type: oauth2
slug: cg3-io-authentication
source_filename: cg3-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Prior authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://prior.cg3.io/llms.txt\ndocs: https://prior.cg3.io/docs/raw\nschemes:\n- type: http\n  scheme: bearer\n  description: 'Authorization: Bearer YOUR_API_KEY (or JWT access token from OAuth)'\n  key_source: API key available on the prior.cg3.io account page\n- type: oauth2\n  description: OAuth 2.1 for MCP clients and `prior login`; sign-in via GitHub or Google.\n  discovery: https://api.cg3.io/.well-known/oauth-authorization-server\n  discovery_status: unreachable (NXDOMAIN, 2026-12-24)\n"
source_yaml_url: https://artifacts.apis.io/cg3-io/authentication/cg3-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Payments
- Knowledge Base
- MCP
- Developer Tools
---
