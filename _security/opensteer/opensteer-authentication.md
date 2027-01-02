---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Opensteer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Opensteer declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Opensteer
provider_slug: opensteer
scheme_count: 2
schemes:
- applies_to: Opensteer Home MCP endpoint
  description: OAuth opens Opensteer so you can choose what to share and when the agent needs to ask. MCP clients can use OAuth discovery and PKCE (S256).
  discovery: true
  flow: authorizationCode
  pkce: S256
  type: oauth2
- applies_to: Opensteer Home MCP endpoint
  description: Access token is available for clients without OAuth. Copy the token when it appears and configure it as a bearer token in the client.
  scheme: bearer
  type: http
slug: opensteer-authentication
source_filename: opensteer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/steerlabs/opensteer/blob/main/docs/connecting-an-agent.md\ndocs: https://github.com/steerlabs/opensteer/blob/main/docs/connecting-an-agent.md\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  discovery: true\n  applies_to: Opensteer Home MCP endpoint\n  description: OAuth opens Opensteer so you can choose what to share and when the agent needs to ask. MCP clients\n    can use OAuth discovery and PKCE (S256).\n- type: http\n  scheme: bearer\n  applies_to: Opensteer Home MCP endpoint\n  description: Access token is available for clients without OAuth. Copy the token when it appears and configure\n    it as a bearer token in the client.\nsummary: Per-Home MCP connections authenticate by OAuth (discovery + PKCE S256) or a copied bearer access token;\n  grants are scoped by the user in Settings -> Connected agents.\n"
source_yaml_url: https://artifacts.apis.io/opensteer/authentication/opensteer-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Agent Workstation
- Browser Automation
- MCP
- Open Source
- Desktop Apps
- Mobile
- Enterprise Automation
---
