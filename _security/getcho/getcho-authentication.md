---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Getcho Authentication
name_suffix: Authentication
oauth_flows: []
overview: Getcho declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Getcho
provider_slug: getcho
scheme_count: 1
schemes:
- applies_to: https://api.getcho.app/mcp
  authorization_servers:
  - https://api.getcho.app
  bearer_methods_supported:
  - header
  evidence: https://api.getcho.app/.well-known/oauth-protected-resource (HTTP 200)
  name: mcp-oauth2
  resource: https://api.getcho.app/mcp
  scopes_supported:
  - business_orders
  type: oauth2
slug: getcho-authentication
source_filename: getcho-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: https://api.getcho.app/.well-known/oauth-protected-resource\nname: Getcho authentication\nnote: No public API reference documents REST authentication for the Last Mile Delivery API (access is granted on request). The only machine-readable auth surface is the OAuth protected-resource metadata (RFC 9728) for the remote MCP server, which returned HTTP 200 on 2026-12-16. The CleanCloud integration is described in llms.txt as \"API key-based setup\", which refers to the CleanCloud side of that integration, not to a Getcho API key.\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: https://api.getcho.app/mcp\n  resource: https://api.getcho.app/mcp\n  authorization_servers:\n  - https://api.getcho.app\n  scopes_supported:\n  - business_orders\n  bearer_methods_supported:\n  - header\n  evidence: https://api.getcho.app/.well-known/oauth-protected-resource (HTTP 200)\n"
source_yaml_url: https://artifacts.apis.io/getcho/authentication/getcho-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Delivery
- Last Mile Delivery
- Logistics
- Same Day Delivery
- Shipping
- E-Commerce
- Dispatch
---
