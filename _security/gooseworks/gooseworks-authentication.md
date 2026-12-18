---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: GooseWorks Authentication
name_suffix: Authentication
oauth_flows: []
overview: GooseWorks declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: GooseWorks
provider_slug: gooseworks
scheme_count: 3
schemes:
- applies_to: https://mcp.gooseworks.ai/mcp
  description: '"Authentication: OAuth where supported" — Claude and ChatGPT OAuth connectors add the server and sign in.'
  name: MCP OAuth
  scopes:
  - mcp:access
  type: oauth2
- applies_to: https://mcp.gooseworks.ai/mcp
  description: Created in Settings → CLI & MCP → Manual setup → Create MCP access token. The token has the `mcp:access` scope and belongs to your user account; shown only once. Example token prefix in the docs is `cal_`.
  header: 'Authorization: Bearer <your-access-token>'
  name: MCP access token
  revocation: Settings → CLI & MCP → Manual setup → Your MCP access tokens → trash icon.
  rotation: Create a new token, update each client, verify, then revoke the old token.
  scheme: bearer
  type: http
- description: '`npx gooseworks login` / `install` open a browser for Google sign-in and save an API key, email, API base URL and mcp_server_url to ~/.gooseworks/credentials.json.'
  docs: https://docs.gooseworks.ai/concepts/cli
  name: CLI Google sign-in
  type: cli-login
slug: gooseworks-authentication
source_filename: gooseworks-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: GooseWorks authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://docs.gooseworks.ai/concepts/mcp-servers\ndocs: https://docs.gooseworks.ai/concepts/mcp-servers\nschemes:\n- type: oauth2\n  name: MCP OAuth\n  applies_to: https://mcp.gooseworks.ai/mcp\n  description: '\"Authentication: OAuth where supported\" — Claude and ChatGPT OAuth connectors add the server and sign in.'\n  scopes:\n  - mcp:access\n- type: http\n  scheme: bearer\n  name: MCP access token\n  applies_to: https://mcp.gooseworks.ai/mcp\n  header: 'Authorization: Bearer <your-access-token>'\n  description: Created in Settings → CLI & MCP → Manual setup → Create MCP access token. The token has the `mcp:access` scope and belongs to your user account; shown only once. Example token prefix in the docs is `cal_`.\n  rotation: Create a new token, update each client, verify, then revoke the old token.\n  revocation: Settings → CLI & MCP → Manual setup → Your MCP access tokens → trash icon.\n\
  - type: cli-login\n  name: CLI Google sign-in\n  description: '`npx gooseworks login` / `install` open a browser for Google sign-in and save an API key, email, API base URL and mcp_server_url to ~/.gooseworks/credentials.json.'\n  docs: https://docs.gooseworks.ai/concepts/cli\nnotes:\n- The token authenticates your client. It does not bypass organization membership, credit requirements, or approvals.\n- Use credentials and server URLs from the same environment; a staging token should connect to the staging MCP server.\n"
source_yaml_url: https://artifacts.apis.io/gooseworks/authentication/gooseworks-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- E-Commerce
- Growth
- Marketing
- Advertising
- MCP
---
