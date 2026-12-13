---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cardboard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cardboard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cardboard
provider_slug: cardboard-ai
scheme_count: 1
schemes:
- applies_to: https://mcp.cardboard.ai/mcp and https://mcp.cardboard.ai/claude
  authorization_servers:
  - https://clerk.cardboard.ai
  - https://www.cardboard.ai
  bearer_methods:
  - header
  note: MCP clients sign in to a Cardboard account; the assistant never receives the Cardboard password.
  scopes:
  - cardboard:read
  - cardboard:edit
  type: oauth2
slug: cardboard-ai-authentication
source_filename: cardboard-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.cardboard.ai/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-02'\nmethod: searched\nsource: https://docs.cardboard.ai/mcp/permissions.md\nsources:\n- https://mcp.cardboard.ai/.well-known/oauth-protected-resource\nname: Cardboard authentication\ndocs: https://docs.cardboard.ai/mcp/permissions\nschemes:\n- type: oauth2\n  applies_to: https://mcp.cardboard.ai/mcp and https://mcp.cardboard.ai/claude\n  authorization_servers:\n  - https://clerk.cardboard.ai\n  - https://www.cardboard.ai\n  scopes:\n  - cardboard:read\n  - cardboard:edit\n  bearer_methods:\n  - header\n  note: MCP clients sign in to a Cardboard account; the assistant never receives the\n    Cardboard password.\n"
source_yaml_url: https://artifacts.apis.io/cardboard-ai/authentication/cardboard-ai-authentication.yml
summary_line: 1 scheme
tags:
- AI Generation
- AI Agents
- Browser App
- Generative AI
- MCP
- Mac App
- Video Editing
---
