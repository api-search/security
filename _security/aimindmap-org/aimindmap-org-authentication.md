---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AIMindMap.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIMindMap.org declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AIMindMap.org
provider_slug: aimindmap-org
scheme_count: 1
schemes:
- applies_to: https://aimindmap.org/mcp
  authorization_url: https://aimindmap.org/api/auth/mcp/authorize
  evidence: https://aimindmap.org/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24)
  flows:
  - authorization_code
  name: oauth2
  pkce: S256
  registration_url: https://aimindmap.org/api/auth/mcp/register
  revocation_url: https://aimindmap.org/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://aimindmap.org/api/auth/mcp/token
  type: oauth2
slug: aimindmap-org-authentication
source_filename: aimindmap-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aimindmap.org/mcp-server.md\ndocs: https://aimindmap.org/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://aimindmap.org/api/auth/mcp/authorize\n  token_url: https://aimindmap.org/api/auth/mcp/token\n  registration_url: https://aimindmap.org/api/auth/mcp/register\n  revocation_url: https://aimindmap.org/api/auth/mcp/revoke\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  applies_to: https://aimindmap.org/mcp\n  evidence: https://aimindmap.org/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24)\nsummary: 'OAuth only. The docs say: \"There are no API keys for now. Sign-in happens through OAuth for every client\". Clients register via a Client ID Metadata Document or dynamic client registration, sign in with PKCE, and receive a token limited to https://aimindmap.org/mcp that refreshes automatically and\
  \ can be revoked.'\n"
source_yaml_url: https://artifacts.apis.io/aimindmap-org/authentication/aimindmap-org-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Mind Mapping
- MCP
- Productivity
- Knowledge Management
- Education
- OAuth
---
