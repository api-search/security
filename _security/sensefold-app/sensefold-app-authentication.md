---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Sensefold MCP endpoint
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sensefold Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sensefold declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sensefold
provider_slug: sensefold-app
scheme_count: 2
schemes:
- evidence: Add `https://api.sensefold.app/mcp` as a remote (Streamable HTTP) MCP server and complete the authorization prompt in the browser. The server supports OAuth 2.1 with PKCE and dynamic client registration, so no client ID or key is needed.
  flows:
  - authorization_code
  how_to_obtain: User initiates browser authorization flow; the server discovers the authorization endpoint automatically and issues an authorization code (PKCE) which is exchanged for an access token.
  name: OAuth 2.1 with PKCE
  type: oauth2
- evidence: 'Agent keys are created in Sensefold under You → For agents with a permission tier (`read_only`, `edit`, or `full`). They start with `lexi_agent_v1_`, are shown in full only once, and can be revoked or rotated at any time. Send the key as `Authorization: Bearer <key>` on every request.'
  header: Authorization
  how_to_obtain: User creates the key in the Sensefold UI (You → For agents) and stores it locally (e.g., in the SENSEFOLD_AGENT_KEY environment variable).
  location: header
  name: Agent key
  type: apiKey
slug: sensefold-app-authentication
source_filename: sensefold-app-authentication.yml
source_heading: Authentication Profile
source_url: https://sensefold.app/for-agents/skill.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sensefold.app/for-agents/skill.md\nsources:\n- https://sensefold.app/for-agents/skill.md\n- https://sensefold.app/docs/connect/claude/\ndescription: Authentication for Sensefold MCP endpoint\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: Add `https://api.sensefold.app/mcp` as a remote (Streamable HTTP) MCP server and complete the authorization prompt in the browser.\n    The server supports OAuth 2.1 with PKCE and dynamic client registration, so no client ID or key is needed.\n  flows:\n  - authorization_code\n  how_to_obtain: User initiates browser authorization flow; the server discovers the authorization endpoint automatically and issues an authorization\n    code (PKCE) which is exchanged for an access token.\n- type: apiKey\n  name: Agent key\n  evidence: 'Agent keys are created in Sensefold under You → For agents with a permission tier (`read_only`,\
  \ `edit`, or `full`). They start with\n    `lexi_agent_v1_`, are shown in full only once, and can be revoked or rotated at any time. Send the key as `Authorization: Bearer <key>` on\n    every request.'\n  location: header\n  header: Authorization\n  how_to_obtain: User creates the key in the Sensefold UI (You → For agents) and stores it locally (e.g., in the SENSEFOLD_AGENT_KEY environment\n    variable).\ndocs: https://sensefold.app/for-agents/skill.md\n"
source_yaml_url: https://artifacts.apis.io/sensefold-app/authentication/sensefold-app-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Personal-Context
- Knowledge Management
- Chrome Extension
- Mobile App
---
