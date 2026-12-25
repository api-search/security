---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fibery-io-openapi-generated.yml
  format: yaml
  label: Fibery HTTP API
  slug: fibery-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fibery-io/openapi/_ae-authored/fibery-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Fibery Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fibery declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Fibery
provider_slug: fibery-io
scheme_count: 3
schemes:
- applies_to:
  - HTTP API (/api/commands and other /api/* routes)
  - GraphQL API
  description: Fibery API uses token-based authentication. Your API token carries the same privileges as your user. Tokens are managed on the workspace "API Tokens" page; limited to 3 per user.
  format: Token YOUR_TOKEN
  id: token
  in: header
  name: Authorization
  token_management:
  - GET /api/tokens — lists all access tokens that were given to current user
  - POST /api/tokens — creates new token for current user
  - DELETE /api/tokens/:token_id — deletes token by id
  type: apiKey
- applies_to:
  - Fibery MCP Server https://mcp.fibery.io/mcp
  description: '"Authentication goes through OAuth 2.0, so no API tokens are needed." Clients such as n8n use Dynamic Client Registration with server URL https://mcp.fibery.io.'
  docs: https://developers.fibery.com/guides/mcp/connecting.md
  id: mcp-oauth2
  type: oauth2
- applies_to:
  - token management endpoints
  description: '"You need to be authenticated with a browser cookie or with an already existing token when accessing these endpoints."'
  id: browser-cookie
  type: cookie
slug: fibery-io-authentication
source_filename: fibery-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://developers.fibery.com/guides/getting-started/authentication.md\ndocs: https://developers.fibery.com/guides/getting-started/authentication.md\nschemes:\n- id: token\n  type: apiKey\n  in: header\n  name: Authorization\n  format: \"Token YOUR_TOKEN\"\n  applies_to: [HTTP API (/api/commands and other /api/* routes), GraphQL API]\n  description: Fibery API uses token-based authentication. Your API token carries the same privileges as your user. Tokens are managed on the workspace \"API Tokens\" page; limited to 3 per user.\n  token_management:\n  - GET /api/tokens — lists all access tokens that were given to current user\n  - POST /api/tokens — creates new token for current user\n  - DELETE /api/tokens/:token_id — deletes token by id\n- id: mcp-oauth2\n  type: oauth2\n  applies_to: [Fibery MCP Server https://mcp.fibery.io/mcp]\n  description: '\"Authentication goes through OAuth 2.0, so no API tokens are needed.\" Clients\
  \ such as n8n use Dynamic Client Registration with server URL https://mcp.fibery.io.'\n  docs: https://developers.fibery.com/guides/mcp/connecting.md\n- id: browser-cookie\n  type: cookie\n  applies_to: [token management endpoints]\n  description: '\"You need to be authenticated with a browser cookie or with an already existing token when accessing these endpoints.\"'\nnotes:\n- Integration-app OAuth (oauth / oauth2 identifiers, POST /oauth1/v1/authorize etc.) is a contract the third-party app implements so Fibery can authenticate to an external service; it is not a way to authenticate to Fibery. See https://developers.fibery.com/guides/integrations/oauth.md\n- No public OAuth scope reference for the Fibery API was found; tokens carry full user privileges.\n"
source_yaml_url: https://artifacts.apis.io/fibery-io/authentication/fibery-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Work Management
- Productivity
- Knowledge Management
- Product Management
- No-Code
- Collaboration
- GraphQL
- MCP
---
