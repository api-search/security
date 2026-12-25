---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Cmssy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cmssy declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Cmssy
provider_slug: cmssy-io
scheme_count: 5
schemes:
- applies_to:
  - Admin GraphQL API
  - Delivery API (draft reads)
  - hosted MCP server
  - '@cmssy/mcp-server (stdio)'
  - CLI
  expiry: After 30, 90 or 365 days, or never
  header: 'Authorization: Bearer cs_...'
  limits: Account-level actions need a session; account, organization and workspace management refuse a cs_ token with FORBIDDEN.
  name: workspace API token
  prefix: cs_
  presets:
  - READ_ONLY (default) - allows reads and blocks every mutation
  - CONTENT_EDITOR - changes to pages, media and individual content records; blocks commerce and administration changes
  - FULL_ACCESS - follows your current role
  revocation: Manual and instant, or on a password change or reset.
  scheme: bearer
  scoping: Tokens are always tenant-scoped - a scoped token reaches only its own workspace; an unscoped one needs x-workspace-id on every request.
  type: http
  workspace_header: x-workspace-id
- description: A key starts with ci_ and names its workspace, so you send no x-workspace-id header. A key has all or some of the scopes of its connection. Rotate key issues a new key with the same scopes; the old one stops working at once.
  name: commerce connection key
  prefix: ci_
  scheme: bearer
  scopes:
  - products:read
  - customers:read
  - inventory:read
  - inventory:adjust
  - inventory:reserve
  - orders:read
  - orders:contact
  - orders:shipping
  - orders:create
  - orders:cancel
  - sales:import
  - shipments:read
  - shipments:write
  - references:read
  - references:write
  - events:read
  type: http
- description: The hosted MCP server at https://api.cmssy.io/mcp accepts signing in to cmssy over OAuth (Claude, Claude Code, Codex custom connectors) or a cs_ token as Bearer. An anonymous initialize returns 401 with a resource_metadata pointer to https://api.cmssy.io/.well-known/oauth-protected-resource/mcp (recorded in apis.yml). Signed-in permissions follow the user's role; the docs do not publish OAuth scope names.
  name: MCP OAuth sign-in
  type: oauth2
- description: Public reads of published content on /public/{org}/{workspace}/graphql need no credentials.
  name: public delivery
  type: none
- description: Browser dashboard session from the login form; required for account-level actions.
  name: session
  type: cookie
slug: cmssy-io-authentication
source_filename: cmssy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.cmssy.com/docs/auth/api-tokens\ndocs: https://www.cmssy.com/docs/auth/api-tokens\nnote: No OpenAPI exists for this provider (GraphQL only), so nothing was derivable by script; everything below is read from the docs.\nschemes:\n- name: workspace API token\n  type: http\n  scheme: bearer\n  prefix: cs_\n  header: 'Authorization: Bearer cs_...'\n  workspace_header: x-workspace-id\n  applies_to:\n  - Admin GraphQL API\n  - Delivery API (draft reads)\n  - hosted MCP server\n  - '@cmssy/mcp-server (stdio)'\n  - CLI\n  expiry: After 30, 90 or 365 days, or never\n  presets:\n  - READ_ONLY (default) - allows reads and blocks every mutation\n  - CONTENT_EDITOR - changes to pages, media and individual content records; blocks commerce and administration changes\n  - FULL_ACCESS - follows your current role\n  scoping: Tokens are always tenant-scoped - a scoped token reaches only its own workspace; an unscoped one needs x-workspace-id\
  \ on every request.\n  limits: Account-level actions need a session; account, organization and workspace management refuse a cs_ token with FORBIDDEN.\n  revocation: Manual and instant, or on a password change or reset.\n- name: commerce connection key\n  type: http\n  scheme: bearer\n  prefix: ci_\n  description: A key starts with ci_ and names its workspace, so you send no x-workspace-id header. A key has all or some of the scopes of its connection. Rotate key issues a new key with the same scopes;\n    the old one stops working at once.\n  scopes:\n  - products:read\n  - customers:read\n  - inventory:read\n  - inventory:adjust\n  - inventory:reserve\n  - orders:read\n  - orders:contact\n  - orders:shipping\n  - orders:create\n  - orders:cancel\n  - sales:import\n  - shipments:read\n  - shipments:write\n  - references:read\n  - references:write\n  - events:read\n- name: MCP OAuth sign-in\n  type: oauth2\n  description: The hosted MCP server at https://api.cmssy.io/mcp accepts signing\
  \ in to cmssy over OAuth (Claude, Claude Code, Codex custom connectors) or a cs_ token as Bearer. An anonymous initialize returns\n    401 with a resource_metadata pointer to https://api.cmssy.io/.well-known/oauth-protected-resource/mcp (recorded in apis.yml). Signed-in permissions follow the user's role; the docs do not publish OAuth\n    scope names.\n- name: public delivery\n  type: none\n  description: Public reads of published content on /public/{org}/{workspace}/graphql need no credentials.\n- name: session\n  type: cookie\n  description: Browser dashboard session from the login form; required for account-level actions.\ntroubleshooting:\n- status: 401\n  meaning: The token was revoked, expired or never existed.\n- status: 403\n  meaning: Check both your token permissions and your workspace role.\ndocs_pages:\n- https://www.cmssy.com/docs/api/commerce-api\n- https://www.cmssy.com/docs/api/mcp\n- https://www.cmssy.com/docs/api/graphql\n"
source_yaml_url: https://artifacts.apis.io/cmssy-io/authentication/cmssy-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Headless CMS
- Content Management
- E-Commerce
- GraphQL
- MCP
- AI Agents
- Next.js
---
