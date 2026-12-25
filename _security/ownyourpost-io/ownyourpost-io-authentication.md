---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Own Your Post Authentication
name_suffix: Authentication
oauth_flows: []
overview: Own Your Post declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Own Your Post
provider_slug: ownyourpost-io
scheme_count: 2
schemes:
- applies_to:
  - REST API /api/v1
  - MCP /mcp
  format: 'Authorization: Bearer sst_...'
  header: Authorization
  in: header
  name: apiKeyBearer
  note: A key belongs to one business and is shown once. It stops working when revoked or when its maker is no longer an owner or admin. Whatever its scope, a key can never approve a post, delete a post, disconnect an account or change billing.
  scheme: bearer
  scopes:
  - read
  - read-write
  type: http
- applies_to:
  - MCP /mcp
  audience: https://ownyourpost.io/mcp
  authorization_server: Supabase Auth OAuth 2.1 server
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: mcpOAuth
  note: The consent page at /oauth/consent lets the person pick one business or all their businesses and either "read" or "read, save posts that wait for approval, and cancel posts that have not gone out". The choice is saved as API key rows.
  pkce: true
  protected_resource_metadata: https://ownyourpost.io/.well-known/oauth-protected-resource/mcp
  type: oauth2
slug: ownyourpost-io-authentication
source_filename: ownyourpost-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://github.com/mack-levine/ownyourpost-app/blob/HEAD/docs/api.md\ndocs: https://github.com/mack-levine/ownyourpost-app/blob/HEAD/docs/api.md\nsummary: The REST API takes a per-business Bearer API key (sst_...), read only or read and write, made by an owner or admin under Settings, API and webhooks; only its SHA-256 is stored. The MCP server at https://ownyourpost.io/mcp takes the same key or an OAuth 2.1 access token issued through Supabase Auth (PKCE, dynamic client registration). OAuth tokens work on the MCP server only.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer sst_...'\n  applies_to: [REST API /api/v1, MCP /mcp]\n  scopes: [read, read-write]\n  note: A key belongs to one business and is shown once. It stops working when revoked or when its maker is no longer an owner or admin. Whatever its scope, a key can never approve a\
  \ post, delete a post, disconnect an account or change billing.\n- name: mcpOAuth\n  type: oauth2\n  flows: [authorizationCode]\n  pkce: true\n  dynamic_client_registration: true\n  authorization_server: Supabase Auth OAuth 2.1 server\n  protected_resource_metadata: https://ownyourpost.io/.well-known/oauth-protected-resource/mcp\n  audience: https://ownyourpost.io/mcp\n  applies_to: [MCP /mcp]\n  note: The consent page at /oauth/consent lets the person pick one business or all their businesses and either \"read\" or \"read, save posts that wait for approval, and cancel posts that have not gone out\". The choice is saved as API key rows.\n"
source_yaml_url: https://artifacts.apis.io/ownyourpost-io/authentication/ownyourpost-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Scheduling
- Content Publishing
- Open Source
- MCP
- AI Agents
- Marketing
---
