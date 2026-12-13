---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Astor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Astor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Astor
provider_slug: astor
scheme_count: 2
schemes:
- applies_to: https://mcp.astor.app
  authorization_servers:
  - https://clerk.astor.app
  bearer_methods:
  - header
  evidence: Anonymous MCP initialize returned 401 with WWW-Authenticate Bearer resource_metadata pointing at the RFC 9728 document (probed 2026-12-09).
  flow: authorizationCode (MCP client sign-in and consent)
  name: Astor MCP OAuth
  protected_resource_metadata: https://mcp.astor.app/.well-known/oauth-protected-resource
  scopes:
  - openid
  - astor:read
  - astor:write
  - offline_access
  type: oauth2
- applies_to: https://www.astor.app/tools/*/data.json and research data.json
  evidence: The JSON tool endpoints listed in https://www.astor.app/llms.txt answered 200 without credentials (probed 2026-12-09).
  name: Public tool data
  type: none
slug: astor-authentication
source_filename: astor-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://www.astor.app/docs/mcp\ndocs: https://www.astor.app/docs/mcp\nname: Astor authentication\nschemes:\n  - name: Astor MCP OAuth\n    type: oauth2\n    applies_to: https://mcp.astor.app\n    flow: authorizationCode (MCP client sign-in and consent)\n    authorization_servers:\n      - https://clerk.astor.app\n    protected_resource_metadata: https://mcp.astor.app/.well-known/oauth-protected-resource\n    bearer_methods: [header]\n    scopes: [openid, astor:read, astor:write, offline_access]\n    evidence: Anonymous MCP initialize returned 401 with WWW-Authenticate Bearer resource_metadata pointing at the RFC 9728 document (probed 2026-12-09).\n  - name: Public tool data\n    type: none\n    applies_to: https://www.astor.app/tools/*/data.json and research data.json\n    evidence: The JSON tool endpoints listed in https://www.astor.app/llms.txt answered 200 without credentials (probed 2026-12-09).\nnotes:\n  - Astor never\
  \ sees your bank or brokerage credentials; accounts connect through Plaid.\n"
source_yaml_url: https://artifacts.apis.io/astor/authentication/astor-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Investing
- Personal Finance
- Wealth Management
- AI Agents
- MCP
- Portfolio Analytics
- Fintech
---
