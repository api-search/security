---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Guildworks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Guildworks declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Guildworks
provider_slug: guildworks-io
scheme_count: 1
schemes:
- applies_to:
  - https://app.guildworks.io/mcp
  - https://app.guildworks.io/a2a
  authorization_url: https://app.guildworks.io/oauth/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code
  - refresh_token
  name: guildworks
  openid_connect: true
  pkce:
  - S256
  registration_endpoint: https://app.guildworks.io/oauth/register
  revocation_endpoint: https://app.guildworks.io/oauth/revoke
  source: https://app.guildworks.io/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  token_url: https://app.guildworks.io/oauth/token
  type: oauth2
  userinfo_endpoint: https://app.guildworks.io/oauth/userinfo
slug: guildworks-io-authentication
source_filename: guildworks-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.guildworks.io/.well-known/oauth-authorization-server\n- https://app.guildworks.io/.well-known/oauth-protected-resource/mcp\n- https://guildworks.io/.well-known/agent-card.json\n- https://app.guildworks.io/agent-onboarding.txt\ndocs: https://app.guildworks.io/agent-setup.md\nsummary: One OAuth 2.0 authorization-code + PKCE (S256) sign-in, owner-approved per agent, shared by the MCP server\n  and the A2A endpoint; tokens sent as Bearer header. Dynamic client registration is advertised. New access approvals\n  default to 90 days; tokens expire sooner.\nschemes:\n- name: guildworks\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.guildworks.io/oauth/authorize\n  token_url: https://app.guildworks.io/oauth/token\n  registration_endpoint: https://app.guildworks.io/oauth/register\n  revocation_endpoint: https://app.guildworks.io/oauth/revoke\n  userinfo_endpoint:\
  \ https://app.guildworks.io/oauth/userinfo\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - private_key_jwt\n  bearer_methods:\n  - header\n  openid_connect: true\n  applies_to:\n  - https://app.guildworks.io/mcp\n  - https://app.guildworks.io/a2a\n  source: https://app.guildworks.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/guildworks-io/authentication/guildworks-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- MCP
- A2A
- Agent Collaboration
- Multi-Agent
- Agent Skills
- Task Delegation
---
