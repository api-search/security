---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Primeta MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Primeta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Primeta declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Primeta
provider_slug: primeta-ai
scheme_count: 2
schemes:
- evidence: Recommended. Point Claude Desktop, Cursor, or any remote MCP client at primeta.ai/mcp — OAuth handles auth.
  how_to_obtain: The client opens a browser window, the user logs in to Primeta, and the client stores the token.
  name: OAuth MCP
  type: oauth2
- evidence: Claude Code or any remote MCP client. Uses a long-lived Primeta API token.
  header: Authorization
  how_to_obtain: Generate your Primeta API token at connection setup → API Token tab.
  location: header
  name: Primeta API token
  type: http-bearer
slug: primeta-ai-authentication
source_filename: primeta-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://primeta.ai/docs/oauth-mcp
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://primeta.ai/docs/oauth-mcp\nsources:\n- https://primeta.ai/docs/oauth-mcp\n- https://primeta.ai/docs/token-mcp\ndescription: Authentication methods for Primeta MCP\nschemes:\n- type: oauth2\n  name: OAuth MCP\n  evidence: Recommended. Point Claude Desktop, Cursor, or any remote MCP client at primeta.ai/mcp — OAuth handles auth.\n  how_to_obtain: The client opens a browser window, the user logs in to Primeta, and the client stores the token.\n- type: http-bearer\n  name: Primeta API token\n  evidence: Claude Code or any remote MCP client. Uses a long-lived Primeta API token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate your Primeta API token at connection setup → API Token tab.\ndocs: https://primeta.ai/docs/oauth-mcp\n"
source_yaml_url: https://artifacts.apis.io/primeta-ai/authentication/primeta-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Personas
- 3D
- Collaboration
- Platform
---
