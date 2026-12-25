---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: draw.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: draw.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: draw.io
provider_slug: draw-io
scheme_count: 2
schemes:
- applies_to: https://mcp.draw.io/mcp (hosted MCP App Server)
  evidence: The server needs no sign-in, so leave authentication off.
  id: none
  type: none
- applies_to: self-hosted MCP App Server (jgraph/drawio-mcp)
  evidence: AUTH_TOKEN (or AUTH_TOKEN_FILE) requires a bearer token
  id: self-hosted-bearer
  optional: true
  scheme: bearer
  type: http
slug: draw-io-authentication
source_filename: draw-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://github.com/jgraph/drawio-mcp/blob/main/mcp-app-server/README.md\nname: draw.io authentication\ndocs: https://www.drawio.com/docs/manual/generate/drawio-mcp-server/\nschemes:\n- id: none\n  type: none\n  applies_to: https://mcp.draw.io/mcp (hosted MCP App Server)\n  evidence: The server needs no sign-in, so leave authentication off.\n- id: self-hosted-bearer\n  type: http\n  scheme: bearer\n  applies_to: self-hosted MCP App Server (jgraph/drawio-mcp)\n  evidence: AUTH_TOKEN (or AUTH_TOKEN_FILE) requires a bearer token\n  optional: true\nnote: Embed mode is a browser postMessage protocol with no credentials; the desktop CLI works on local files.\n"
source_yaml_url: https://artifacts.apis.io/draw-io/authentication/draw-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Diagramming
- Diagrams
- Open Source
- Visualization
- Collaboration
- Model Context Protocol
---
