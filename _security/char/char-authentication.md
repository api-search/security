---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Char Authentication
name_suffix: Authentication
oauth_flows: []
overview: Char declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Char
provider_slug: char
scheme_count: 2
schemes:
- applies_to: https://api.char.com/mcp
  authorization_server: https://auth.char.com
  description: '"Sign-in: OAuth with PKCE. An unauthenticated request gets HTTP 401 with a WWW-Authenticate header naming https://api.char.com/.well-known/oauth-protected-resource/mcp. That document names the authorization server, https://auth.char.com, which supports dynamic client registration."'
  dynamic_client_registration: true
  flow: authorizationCode
  name: charOAuth
  pkce: true
  protected_resource_metadata: https://api.char.com/.well-known/oauth-protected-resource/mcp
  scopes:
  - char:read
  - char:write
  - char:delete
  - char:charlie
  type: oauth2
- applies_to: char mcp (local stdio server run by the Char CLI)
  description: The local `char mcp` stdio server needs "no sign-in beyond the Mac's Char account" (char.com/skills/char/references/cli.md).
  name: localMacAccount
  type: none
slug: char-authentication
source_filename: char-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://char.com/skills/char/references/setup.md\ndocs: https://docs.char.com/connect-agents\nschemes:\n- name: charOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  applies_to: https://api.char.com/mcp\n  authorization_server: https://auth.char.com\n  protected_resource_metadata: https://api.char.com/.well-known/oauth-protected-resource/mcp\n  dynamic_client_registration: true\n  scopes: [char:read, char:write, char:delete, char:charlie]\n  description: >-\n    \"Sign-in: OAuth with PKCE. An unauthenticated request gets HTTP 401 with a WWW-Authenticate header naming\n    https://api.char.com/.well-known/oauth-protected-resource/mcp. That document names the authorization server,\n    https://auth.char.com, which supports dynamic client registration.\"\n- name: localMacAccount\n  type: none\n  applies_to: char mcp (local stdio server run by the Char CLI)\n  description: >-\n    The local `char mcp` stdio server\
  \ needs \"no sign-in beyond the Mac's Char account\" (char.com/skills/char/references/cli.md).\nnotes: >-\n  Char publishes no OpenAPI; this profile is read from the MCP setup docs. The docs state that \"Any Char account can connect; it\n  doesn't take a paid plan.\" Auth endpoints were not called (probe-safety rule).\n"
source_yaml_url: https://artifacts.apis.io/char/authentication/char-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI
- Productivity
- Note Taking
- Meeting Notes
- AI Agents
- Model Context Protocol
- Mac
---
