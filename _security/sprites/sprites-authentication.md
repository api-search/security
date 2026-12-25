---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sprites Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sprites declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sprites
provider_slug: sprites
scheme_count: 1
schemes:
- authorization_servers:
  - https://codegen-backend.sprites.ai
  bearer_methods:
  - header
  evidence:
  - note: probed 2026-12-23 with GET
    status: 200
    url: https://mcp.sprites.ai/.well-known/oauth-protected-resource
  - quote: You sign in with OAuth and the connector acts on your workspace. No API keys in a config file, no shared service account, and revoking the grant kills the very next call.
    url: https://www.sprites.ai/mcp
  name: sprites_oauth
  resource: https://mcp.sprites.ai/mcp
  scopes:
  - sprites.read
  - sprites.write
  type: oauth2
slug: sprites-authentication
source_filename: sprites-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.sprites.ai/mcp\ndocs: https://www.sprites.ai/mcp\nsummary: 'Sprites has no REST API and no API keys for customers. The only programmatic surface, the remote MCP server at https://mcp.sprites.ai/mcp, uses OAuth: the user signs in with their Sprites account,\n  and the grant is bound to that exact resource URL. Its OAuth protected-resource metadata (RFC 9728) names authorization server https://codegen-backend.sprites.ai, scopes sprites.read and sprites.write,\n  and bearer tokens in the header. Unauthenticated tools/list returns 401.'\nschemes:\n- name: sprites_oauth\n  type: oauth2\n  bearer_methods:\n  - header\n  authorization_servers:\n  - https://codegen-backend.sprites.ai\n  resource: https://mcp.sprites.ai/mcp\n  scopes:\n  - sprites.read\n  - sprites.write\n  evidence:\n  - url: https://mcp.sprites.ai/.well-known/oauth-protected-resource\n    status: 200\n    note: probed 2026-12-23 with GET\n  - url: https://www.sprites.ai/mcp\n\
  \    quote: You sign in with OAuth and the connector acts on your workspace. No API keys in a config file, no shared service account, and revoking the grant kills the very next call.\nrevocation: Revoke the grant from the MCP client or from Sprites; \"The next call after a revoke fails, not the one after that\" (https://www.sprites.ai/mcp).\n"
source_yaml_url: https://artifacts.apis.io/sprites/authentication/sprites-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Artificial Intelligence
- AI Agents
- Marketing Automation
- Video Ads
- MCP
---
