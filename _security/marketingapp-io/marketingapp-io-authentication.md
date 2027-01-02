---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: marketingapp.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: marketingapp.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: marketingapp.io
provider_slug: marketingapp-io
scheme_count: 1
schemes:
- applies_to: https://marketingapp.io/mcp/
  description: Personal token created by the human under Agent in the app sidebar; it belongs only in the MCP client configuration and can be revoked at any time.
  evidence:
  - quote: 'Server: `https://marketingapp.io/mcp/` · Transport: Streamable HTTP · Header: `Authorization: Bearer <SCHLÜSSEL>`'
    url: https://marketingapp.io/agent.md
  - note: Anonymous request answered with WWW-Authenticate Bearer error="invalid_token".
    status: 401
    url: https://marketingapp.io/mcp/
  format: Bearer mct_…
  header: Authorization
  issued_at: https://marketingapp.io/app/agent
  name: workspace-token
  revocable: true
  scheme: bearer
  token_prefix: mct_
  type: http
slug: marketingapp-io-authentication
source_filename: marketingapp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://marketingapp.io/agent.md\ndocs: https://marketingapp.io/agent.md\nschemes:\n- name: workspace-token\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Bearer mct_…'\n  token_prefix: mct_\n  issued_at: https://marketingapp.io/app/agent\n  applies_to: https://marketingapp.io/mcp/\n  revocable: true\n  description: Personal token created by the human under Agent in the app sidebar; it belongs only in the MCP client configuration and can be revoked at any time.\n  evidence:\n  - url: https://marketingapp.io/agent.md\n    quote: 'Server: `https://marketingapp.io/mcp/` · Transport: Streamable HTTP · Header: `Authorization: Bearer <SCHLÜSSEL>`'\n  - url: https://marketingapp.io/mcp/\n    status: 401\n    note: Anonymous request answered with WWW-Authenticate Bearer error=\"invalid_token\".\noauth:\n  supported: false\n  note: The 401 challenge advertises resource_metadata https://marketingapp.io/.well-known/oauth-protected-resource/mcp/,\
  \ which returned 404 on 2026-12-25; no authorization server metadata was published (/.well-known/oauth-authorization-server 404).\n"
source_yaml_url: https://artifacts.apis.io/marketingapp-io/authentication/marketingapp-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- Instagram
- Social Media
- Video
- Analytics
- MCP
- AI Agents
---
