---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Skiffly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skiffly declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Skiffly
provider_slug: skiffly-dev
scheme_count: 4
schemes:
- header: 'Authorization: Bearer <session token>'
  name: account-token
  obtain: '`skiffly login` stores one (prefix skiffly_acct_… per the MCP guide)'
  scheme: bearer
  scope: every workspace of the user
  type: http
- header: 'Authorization: Bearer skiffly_…'
  name: workspace-token
  obtain: 'Settings → Developer → Create token, or apiTokenCreate(input: { name, workspaceId, scopes })'
  scheme: bearer
  scope: one workspace; `read` or `write` scope
  type: http
- expiry: 'Project tokens expire after 90 days by default; expiresAt can set anything up to one year. Only workspace owners can create tokens without an expiry (neverExpires: true).'
  header: 'Project-Access-Token: skiffly_project_…'
  in: header
  name: project-token
  scope: 'one environment of one project: deploy, variables, logs, domains, volumes'
  type: apiKey
- applies_to: remote MCP server https://mcp.skiffly.dev/mcp
  detail: OAuth 2.1 with PKCE, dynamic client registration and discovery under /.well-known/oauth-authorization-server; scopes read and write; issues a 1-hour access token plus a refresh token.
  docs: https://skiffly.dev/docs/guides/mcp
  name: mcp-oauth
  type: oauth2
slug: skiffly-dev-authentication
source_filename: skiffly-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://skiffly.dev/docs/guides/public-api.md\ndocs: https://skiffly.dev/docs/guides/public-api\nschemes:\n- name: account-token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <session token>'\n  scope: every workspace of the user\n  obtain: '`skiffly login` stores one (prefix skiffly_acct_… per the MCP guide)'\n- name: workspace-token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer skiffly_…'\n  scope: 'one workspace; `read` or `write` scope'\n  obtain: 'Settings → Developer → Create token, or apiTokenCreate(input: { name, workspaceId, scopes })'\n- name: project-token\n  type: apiKey\n  in: header\n  header: 'Project-Access-Token: skiffly_project_…'\n  scope: 'one environment of one project: deploy, variables, logs, domains, volumes'\n  expiry: 'Project tokens expire after 90 days by default; expiresAt can set anything up to one year. Only workspace owners can create tokens without an\
  \ expiry (neverExpires: true).'\n- name: mcp-oauth\n  type: oauth2\n  applies_to: remote MCP server https://mcp.skiffly.dev/mcp\n  detail: 'OAuth 2.1 with PKCE, dynamic client registration and discovery under /.well-known/oauth-authorization-server; scopes read and write; issues a 1-hour access token plus a refresh token.'\n  docs: https://skiffly.dev/docs/guides/mcp\nnotes: 'Tokens are shown once. Anything outside the token scope returns FORBIDDEN; expired tokens return UNAUTHENTICATED. The MCP guide documents the remote endpoint as https://mcp.skiffly.dev/mcp, while apis.yml records https://api.skiffly.dev/mcp.'\n"
source_yaml_url: https://artifacts.apis.io/skiffly-dev/authentication/skiffly-dev-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Platform-as-a-Service
- Hosting
- Deployment
- Database
- GraphQL
- MCP
- CLI
- Containers
---
