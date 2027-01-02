---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Superlogical Authentication
name_suffix: Authentication
oauth_flows: []
overview: Superlogical declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Superlogical
provider_slug: superlogical
scheme_count: 2
schemes:
- applies_to: Rex Server API
  description: Rex Server listens only on Unix sockets by default; remote clients reach it over SSH (ssh://[USER@]HOST[:PORT][/SOCKET]) or Tailscale. Today Rex trusts a caller based only on how they connect; a built-in authentication and authorization system, including support for existing SSH keys, is planned. Anonymous plain HTTP requires --allow-anonymous.
  docs: https://www.superlogical.com/rex/docs/linux/remote-access
  name: Rex Server connection trust
  type: connection
- applies_to: Rex Community MCP
  authorization_url: https://www.superlogical.com/rex/community-mcp/authorize
  docs: https://www.superlogical.com/rex/docs/community/community-mcp
  flows:
  - authorization_code
  identity_provider: Discord (Rex Discord membership required)
  name: Community MCP OAuth 2.1
  pkce: S256
  registration_url: https://www.superlogical.com/rex/community-mcp/register
  token_endpoint_auth_methods:
  - none
  token_url: https://www.superlogical.com/rex/community-mcp/token
  type: oauth2
slug: superlogical-authentication
source_filename: superlogical-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Superlogical authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.superlogical.com/rex/docs/linux/remote-access\n- https://www.superlogical.com/rex/docs/security/adopt-rex-at-work\n- https://www.superlogical.com/rex/docs/community/community-mcp\n- https://www.superlogical.com/.well-known/oauth-protected-resource/rex/community-mcp\nschemes:\n- name: Rex Server connection trust\n  type: connection\n  applies_to: Rex Server API\n  description: Rex Server listens only on Unix sockets by default; remote clients reach it over SSH (ssh://[USER@]HOST[:PORT][/SOCKET]) or Tailscale. Today Rex trusts a caller based only on how they connect; a built-in authentication and authorization system, including support for existing SSH keys, is planned. Anonymous plain HTTP requires --allow-anonymous.\n  docs: https://www.superlogical.com/rex/docs/linux/remote-access\n- name: Community MCP OAuth 2.1\n  type: oauth2\n  applies_to: Rex Community MCP\n  flows: [authorization_code]\n\
  \  pkce: S256\n  authorization_url: https://www.superlogical.com/rex/community-mcp/authorize\n  token_url: https://www.superlogical.com/rex/community-mcp/token\n  registration_url: https://www.superlogical.com/rex/community-mcp/register\n  token_endpoint_auth_methods: [none]\n  identity_provider: Discord (Rex Discord membership required)\n  docs: https://www.superlogical.com/rex/docs/community/community-mcp\n"
source_yaml_url: https://artifacts.apis.io/superlogical/authentication/superlogical-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Terminal
- Multiplexer
- Developer Tools
- Command Line
- Agents
- Self-Hosted
- MCP
---
