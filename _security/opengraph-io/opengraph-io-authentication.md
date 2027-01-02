---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opengraph-io-api-openapi-generated.yml
  format: yaml
  label: OpenGraph.io API
  slug: opengraph-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengraph-io/openapi/_ae-authored/opengraph-io-api-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: OpenGraph.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenGraph.io declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: OpenGraph.io
provider_slug: opengraph-io
scheme_count: 3
schemes:
- applies_to: REST API (opengraph.io/api/*)
  in: query
  name: appId
  parameter: app_id
  rotation: Generate a new App ID in the dashboard and delete the old one.
  type: apiKey
- applies_to: MCP server https://mcp.opengraph.io/mcp
  authorization_endpoint: https://dashboard-api.opengraph.io/oauth/authorize
  name: mcpOAuth
  registration_endpoint: https://dashboard-api.opengraph.io/oauth/register
  scopes:
  - mcp
  token_endpoint: https://dashboard-api.opengraph.io/oauth/token
  type: oauth2
- applies_to: MCP server (web data and image tools only)
  in: header
  name: mcpAppIdHeader
  parameter: x-app-id
  type: apiKey
slug: opengraph-io-authentication
source_filename: opengraph-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.opengraph.io/docs/concepts/auth; https://www.opengraph.io/docs/mcp/authentication; https://mcp.opengraph.io/.well-known/oauth-protected-resource; https://dashboard-api.opengraph.io/.well-known/oauth-authorization-server\ndocs: https://www.opengraph.io/docs/concepts/auth\nsummary: REST calls authenticate with an App ID passed as the app_id query parameter. The hosted MCP server accepts an OAuth 2.1 bearer token (authorization server dashboard-api.opengraph.io,\n  scope mcp, dynamic client registration advertised) or a static x-app-id header; Open Graph Audit and Link Preview MCP tools require OAuth.\nschemes:\n- name: appId\n  type: apiKey\n  in: query\n  parameter: app_id\n  applies_to: REST API (opengraph.io/api/*)\n  rotation: Generate a new App ID in the dashboard and delete the old one.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://mcp.opengraph.io/mcp\n  authorization_endpoint: https://dashboard-api.opengraph.io/oauth/authorize\n\
  \  token_endpoint: https://dashboard-api.opengraph.io/oauth/token\n  registration_endpoint: https://dashboard-api.opengraph.io/oauth/register\n  scopes:\n  - mcp\n- name: mcpAppIdHeader\n  type: apiKey\n  in: header\n  parameter: x-app-id\n  applies_to: MCP server (web data and image tools only)\n"
source_yaml_url: https://artifacts.apis.io/opengraph-io/authentication/opengraph-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Open Graph
- Link Previews
- Web Scraping
- Screenshots
- Markdown
- MCP
- Metadata
- oEmbed
- Web Data
---
