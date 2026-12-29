---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: QueryPanel Authentication
name_suffix: Authentication
oauth_flows: []
overview: QueryPanel declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QueryPanel
provider_slug: querypanel-io
scheme_count: 2
schemes:
- applies_to:
  - querypanel-io:querypanel-api
  bearerFormat: JWT
  description: 'Requests are signed with RS256 using the workspace private key. The payload includes organizationId (workspace) and tenantId (customer); optional userId and scopes narrow the token. The React embed sends it as Authorization: Bearer. QueryPanel verifies the token with the workspace public key; the private key never leaves the customer server.'
  name: tenantJwt
  scheme: bearer
  sources:
  - https://querypanel.io/docs/jwt
  - https://querypanel.io/docs/react-sdk
  type: http
- applies_to:
  - querypanel-io:querypanel-mcp
  description: The remote MCP connector (https://mcp.querypanel.io/mcp, Streamable HTTP) asks the user to sign in and approve a workspace; "Any other MCP client with OAuth works with the connector URL". Flows, endpoints and scopes are not documented.
  name: mcpOAuth
  sources:
  - https://querypanel.io/docs/claude-dashboards
  type: oauth2
slug: querypanel-io-authentication
source_filename: querypanel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://querypanel.io/docs/jwt\ndocs: https://querypanel.io/docs/jwt\nsummary:\n  api: Tenant JWT bearer tokens (RS256) signed by the customer backend with the workspace service private key\n  mcp: OAuth sign-in on the remote MCP connector\nschemes:\n- name: tenantJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Requests are signed with RS256 using the workspace private key. The payload includes organizationId (workspace)\n    and tenantId (customer); optional userId and scopes narrow the token. The React embed sends it as Authorization: Bearer.\n    QueryPanel verifies the token with the workspace public key; the private key never leaves the customer server.'\n  sources:\n  - https://querypanel.io/docs/jwt\n  - https://querypanel.io/docs/react-sdk\n  applies_to:\n  - querypanel-io:querypanel-api\n- name: mcpOAuth\n  type: oauth2\n  description: The remote MCP connector (https://mcp.querypanel.io/mcp,\
  \ Streamable HTTP) asks the user to sign in and approve\n    a workspace; \"Any other MCP client with OAuth works with the connector URL\". Flows, endpoints and scopes are not documented.\n  sources:\n  - https://querypanel.io/docs/claude-dashboards\n  applies_to:\n  - querypanel-io:querypanel-mcp\nrelated_docs:\n- https://querypanel.io/docs/node-sdk\n- https://querypanel.io/docs/react-sdk\n- https://querypanel.io/docs/claude-dashboards\n"
source_yaml_url: https://artifacts.apis.io/querypanel-io/authentication/querypanel-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Embedded Analytics
- Analytics
- Artificial Intelligence
- Text To SQL
- SaaS
- Multi-Tenant
- SDK
- MCP
- Dashboards
---
