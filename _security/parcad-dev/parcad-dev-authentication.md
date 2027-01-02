---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ParCAD Authentication
name_suffix: Authentication
oauth_flows: []
overview: ParCAD declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ParCAD
provider_slug: parcad-dev
scheme_count: 2
schemes:
- applies_to: https://mcp.parcad.dev/mcp
  authorization_servers:
  - https://mcp.parcad.dev
  bearer_methods:
  - header
  evidence: 'README: "Add https://mcp.parcad.dev/mcp to your AI client and sign in with GitHub or Google when it asks." Unauthenticated MCP initialize answered 401 with WWW-Authenticate Bearer ... scope="mcp" (recorded in mcp/parcad-dev-mcp.yml).'
  identity_providers:
  - GitHub
  - Google
  name: oauth2
  protected_resource_metadata: https://mcp.parcad.dev/.well-known/oauth-protected-resource/mcp
  scopes:
  - mcp
  type: oauth2
- applies_to: http://127.0.0.1:4242/mcp
  evidence: 'README: "ParCAD also runs on your own computer, free and with no account" (mcp.parcad.dev landing).'
  name: none-local
  type: none
slug: parcad-dev-authentication
source_filename: parcad-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/ierehon1905/parcad/main/README.md\ndocs: https://raw.githubusercontent.com/ierehon1905/parcad/main/README.md\nsummary: The hosted MCP server at mcp.parcad.dev requires OAuth 2.0 sign-in with GitHub or Google (scope \"mcp\"), advertised through RFC 9728 protected resource metadata. Local use (desktop app, parcad serve, parcad mcp) needs no account.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.parcad.dev/mcp\n  identity_providers: [GitHub, Google]\n  scopes: [mcp]\n  protected_resource_metadata: https://mcp.parcad.dev/.well-known/oauth-protected-resource/mcp\n  authorization_servers: [https://mcp.parcad.dev]\n  bearer_methods: [header]\n  evidence: 'README: \"Add https://mcp.parcad.dev/mcp to your AI client and sign in with GitHub or Google when it asks.\" Unauthenticated MCP initialize answered 401 with WWW-Authenticate Bearer ... scope=\"mcp\" (recorded in mcp/parcad-dev-mcp.yml).'\n\
  - name: none-local\n  type: none\n  applies_to: http://127.0.0.1:4242/mcp\n  evidence: 'README: \"ParCAD also runs on your own computer, free and with no account\" (mcp.parcad.dev landing).'\n"
source_yaml_url: https://artifacts.apis.io/parcad-dev/authentication/parcad-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CAD
- 3D Printing
- MCP
- AI Agents
- Open Source
- Design
---
