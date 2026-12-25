---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DevPrism Authentication
name_suffix: Authentication
oauth_flows: []
overview: DevPrism declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DevPrism
provider_slug: devprism-io
scheme_count: 1
schemes:
- applies_to: https://app.devprism.io/mcp
  header: Authorization
  in: header
  name: devprismApiToken
  non_interactive: true
  notes:
  - 'Dedicated tokens: the server refuses the session token of the web app.'
  - 'Instant revocation: a revoked token loses access on the next call.'
  - 'Role enforcement: a token never does more than its owner.'
  - 'Tenant isolation: a token belongs to one organization and only reads its data.'
  obtain: In the DevPrism web app, open Settings → API Tokens and create a token with the mcp:read scope. Add mcp:write to allow actions. The token starts with dvp_ and is shown only once.
  scheme: bearer
  scopes:
  - mcp:read
  - mcp:write
  token_prefix: dvp_
  type: http
slug: devprism-io-authentication
source_filename: devprism-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://devprism.io/mcp/\ndocs: https://devprism.io/mcp/\nsummary: The only published programmatic surface (the remote MCP server at https://app.devprism.io/mcp) authenticates with a DevPrism API token sent as a Bearer token. No OpenAPI is published, so nothing is derived from a contract.\nschemes:\n- name: devprismApiToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  token_prefix: dvp_\n  applies_to: https://app.devprism.io/mcp\n  obtain: \"In the DevPrism web app, open Settings → API Tokens and create a token with the mcp:read scope. Add mcp:write to allow actions. The token starts with dvp_ and is shown only once.\"\n  scopes: [mcp:read, mcp:write]\n  notes:\n  - \"Dedicated tokens: the server refuses the session token of the web app.\"\n  - \"Instant revocation: a revoked token loses access on the next call.\"\n  - \"Role enforcement: a token never does more than its owner.\"\n  - \"Tenant isolation:\
  \ a token belongs to one organization and only reads its data.\"\n  non_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/devprism-io/authentication/devprism-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Engineering Intelligence
- Developer Productivity
- DORA Metrics
- AI Impact Analytics
- Model Context Protocol
- Software Delivery Analytics
---
