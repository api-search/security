---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: soupup.ai Green Screen Memes, VFX Overlays & Chroma-Key MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: soupup.ai Green Screen Memes, VFX Overlays & Chroma-Key MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: soupup.ai Green Screen Memes, VFX Overlays & Chroma-Key MCP
provider_slug: soupup-ai
scheme_count: 1
schemes:
- applies_to:
  - https://greenscreen.soupup.ai/mcp
  - https://greenscreen.soupup.ai/api/search
  - https://greenscreen.soupup.ai/api/health
  - https://greenscreen.soupup.ai/greenscreen-manifest.json
  evidence: '"## Machine-Readable Endpoints (Zero Auth)" (https://greenscreen.soupup.ai/llms.txt)'
  name: zero-auth
  type: none
slug: soupup-ai-authentication
source_filename: soupup-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://greenscreen.soupup.ai/llms.txt\ndocs: https://greenscreen.soupup.ai/llms.txt\nsummary: >-\n  The Green Screen surface is published as zero-auth. The llms.txt lists the MCP server, MCP discovery,\n  A2A agent card, REST search, catalog manifest and health endpoint under the heading\n  \"Machine-Readable Endpoints (Zero Auth)\", and the homepage says \"0 auth\" and \"No Login\". The A2A\n  agent card at /.well-known/agent-card.json declares no securitySchemes. No OpenAPI exists to derive\n  schemes from. (SoupUp Studio, the paid product at studio.soupup.ai, uses Google Sign-In; the trust\n  page documents its OAuth scopes. That is an end-user app login, not an API auth scheme.)\nschemes:\n- type: none\n  name: zero-auth\n  applies_to:\n  - https://greenscreen.soupup.ai/mcp\n  - https://greenscreen.soupup.ai/api/search\n  - https://greenscreen.soupup.ai/api/health\n  - https://greenscreen.soupup.ai/greenscreen-manifest.json\n\
  \  evidence: '\"## Machine-Readable Endpoints (Zero Auth)\" (https://greenscreen.soupup.ai/llms.txt)'\n"
source_yaml_url: https://artifacts.apis.io/soupup-ai/authentication/soupup-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Green Screen
- Chroma Key
- Video Editing
- VFX
- Memes
- MCP
- AI Agents
- Media Assets
---
