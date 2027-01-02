---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Next Everything Authentication
name_suffix: Authentication
oauth_flows: []
overview: Next Everything declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Next Everything
provider_slug: nexteverything-io
scheme_count: 1
schemes:
- applies_to: https://mcp.nexteverything.io/mcp
  description: Authentication is a bearer token in the Authorization header. Replace nx_live_your_key with the key from your dashboard.
  header: Authorization
  in: header
  key_management: https://nexteverything.io/dashboard/
  key_prefix: nx_live_
  name: apiKeyBearer
  scheme: bearer
  type: http
slug: nexteverything-io-authentication
source_filename: nexteverything-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nexteverything.io/docs/\ndocs: https://nexteverything.io/docs/#clients\nsummary: The MCP server authenticates with a bearer API key (prefix nx_live_) sent in the Authorization header; the key is created in the account dashboard. No OAuth discovery documents are served on mcp.nexteverything.io (/.well-known/oauth-protected-resource 404 on 2026-12-25).\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: nx_live_\n  description: 'Authentication is a bearer token in the Authorization header. Replace nx_live_your_key with the key from your dashboard.'\n  key_management: https://nexteverything.io/dashboard/\n  applies_to: https://mcp.nexteverything.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/nexteverything-io/authentication/nexteverything-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Electronic Components
- Hardware
- Bill of Materials
- Procurement
- AI Agents
---
