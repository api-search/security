---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: LinkLore Authentication
name_suffix: Authentication
oauth_flows: []
overview: LinkLore declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LinkLore
provider_slug: linklore-io
scheme_count: 2
schemes:
- applies_to: https://api.linklore.io/mcp (remote MCP)
  authorizationUrl: https://9kfq2r.linklore.io/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  identity_provider: Google sign-in (per connect/web and the privacy policy)
  issuer: https://9kfq2r.linklore.io
  name: oauth2
  pkce: S256
  registrationUrl: https://9kfq2r.linklore.io/oauth/register
  scopes:
  - lore:read
  - lore:write
  tokenUrl: https://9kfq2r.linklore.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: local stdio server (uvx llre / npx llre)
  name: none
  note: Local use needs no account; `uvx llre login` (browser Google login) is only for backup and team sync.
  type: none
slug: linklore-io-authentication
source_filename: linklore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.linklore.io/.well-known/oauth-authorization-server\n- https://api.linklore.io/.well-known/oauth-protected-resource/mcp\n- https://linklore.io/connect/web/\ndocs: https://linklore.io/connect/web/\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://api.linklore.io/mcp (remote MCP)\n  flow: authorizationCode\n  issuer: https://9kfq2r.linklore.io\n  authorizationUrl: https://9kfq2r.linklore.io/oauth/authorize\n  tokenUrl: https://9kfq2r.linklore.io/oauth/token\n  registrationUrl: https://9kfq2r.linklore.io/oauth/register\n  pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  scopes: [lore:read, lore:write]\n  identity_provider: Google sign-in (per connect/web and the privacy policy)\n- name: none\n  type: none\n  applies_to: local stdio server (uvx llre / npx llre)\n  note: Local use needs no account; `uvx llre login` (browser\
  \ Google login) is only for backup and team sync.\nsummary: >-\n  Remote MCP uses OAuth 2.0 authorization code with PKCE and dynamic client registration (RFC 8414 metadata,\n  RFC 9728 protected-resource metadata advertised in the 401 WWW-Authenticate header). The local stdio server\n  is unauthenticated.\n"
source_yaml_url: https://artifacts.apis.io/linklore-io/authentication/linklore-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- AI Agents
- Developer Tools
- Knowledge Management
- Memory
- Coding Agents
---
