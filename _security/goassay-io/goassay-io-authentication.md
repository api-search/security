---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Assay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Assay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Assay
provider_slug: goassay-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  description: 'Protected-resource metadata (HTTP 200) names app.goassay.io as authorization server for the MCP resource; authorization-server metadata (HTTP 200) lists authorization_code with S256 PKCE, public clients, scope mcp. The README says: "The first time it talks to the marketplace a browser tab opens on https://app.goassay.io: sign in with your Assay account and press Allow." In Codex: codex mcp login assay. Anonymous MCP initialize returns 401.'
  dynamic_client_registration: https://app.goassay.io/oauth/register
  flow: authorization_code
  issuer: https://app.goassay.io
  name: oauth2
  pkce: S256
  resource: https://app.goassay.io/mcp
  scopes:
  - mcp
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: goassay-io-authentication
source_filename: goassay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.goassay.io/.well-known/oauth-protected-resource\n- https://app.goassay.io/.well-known/oauth-authorization-server\ndocs: https://github.com/goassay/assay-plugins/blob/master/README.md\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://app.goassay.io\n  scopes: [mcp]\n  dynamic_client_registration: https://app.goassay.io/oauth/register\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  resource: https://app.goassay.io/mcp\n  description: 'Protected-resource metadata (HTTP 200) names app.goassay.io as authorization server for the MCP resource; authorization-server metadata (HTTP 200) lists authorization_code with S256 PKCE, public clients, scope mcp. The README says: \"The first time it talks to the marketplace a browser tab opens on https://app.goassay.io: sign in with your Assay account and press Allow.\" In Codex: codex mcp login assay. Anonymous\
  \ MCP initialize returns 401.'\nnon_interactive: false\n"
source_yaml_url: https://artifacts.apis.io/goassay-io/authentication/goassay-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Marketplace
- Model Context Protocol
- Task Outsourcing
- Payments
---
