---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nim Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nim declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nim
provider_slug: nim
scheme_count: 1
schemes:
- authorize_url: https://mcp.nim.video/mcp/authorize
  evidence: '"grant_types_supported":["authorization_code"]'
  flows:
  - authorization_code
  how_to_obtain: none
  name: OAuth2
  type: oauth2
slug: nim-authentication
source_filename: nim-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.nim.video/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mcp.nim.video/.well-known/oauth-protected-resource/mcp\nsources:\n- https://mcp.nim.video/.well-known/oauth-protected-resource/mcp\n- https://mcp.nim.video/.well-known/oauth-authorization-server\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: '\"grant_types_supported\":[\"authorization_code\"]'\n  flows:\n  - authorization_code\n  authorize_url: https://mcp.nim.video/mcp/authorize\n  how_to_obtain: none\ndocs: https://mcp.nim.video/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/nim/authentication/nim-authentication.yml
summary_line: 1 scheme
tags:
- AI Video Generation
- Image Generation
- Templates
- Creators Platform
- AI Models
- MCP integration
---
