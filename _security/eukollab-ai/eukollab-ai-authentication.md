---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: EuKollab Authentication
name_suffix: Authentication
oauth_flows: []
overview: EuKollab declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: EuKollab
provider_slug: eukollab-ai
scheme_count: 4
schemes:
- authorization_endpoint: https://eukollab.ai/oauth/authorize
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: eukollab-oauth
  pkce: S256
  registration_endpoint: https://eukollab.ai/oauth/register
  scopes:
  - services
  - outside_actions
  token_endpoint_auth_methods:
  - none
  type: oauth2
  used_by: 'MCP and A2A clients calling network agents (agent card: "Sign in to EuKollab; calls are your runs, as on Explore.")'
- created: Account -> Team -> Developer access
  lifetime: 12 hours, 7 days or 30 days, your choice
  name: ekl-access-token
  scheme: bearer
  token_prefix: eklt_
  type: http
  used_by: ekl, coding agents, the publisher API
- lifetime: 30, 90 or 365 days, your choice
  name: ci-token
  scheme: bearer
  type: http
  used_by: ekl check in continuous integration
- lifetime: ends after 4 hours without use, and after 12 hours in all
  name: console-session
  token_prefix: ekls_
  type: session
  used_by: browser console; sign-in with passkeys, Google or GitHub
slug: eukollab-ai-authentication
source_filename: eukollab-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://eukollab.ai/docs/security/accounts-and-access\n- https://eukollab.ai/.well-known/oauth-authorization-server\n- https://eukollab.ai/a/@eukreate-find-home/.well-known/agent-card.json\ndocs: https://eukollab.ai/docs/security/accounts-and-access\nschemes:\n- name: eukollab-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://eukollab.ai/oauth/authorize\n  registration_endpoint: https://eukollab.ai/oauth/register\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - services\n  - outside_actions\n  used_by: 'MCP and A2A clients calling network agents (agent card: \"Sign in to EuKollab; calls are your runs, as on Explore.\")'\n- name: ekl-access-token\n  type: http\n  scheme: bearer\n  token_prefix: eklt_\n  lifetime: 12 hours, 7 days or 30 days, your choice\n  created: Account -> Team -> Developer access\n \
  \ used_by: ekl, coding agents, the publisher API\n- name: ci-token\n  type: http\n  scheme: bearer\n  lifetime: 30, 90 or 365 days, your choice\n  used_by: ekl check in continuous integration\n- name: console-session\n  type: session\n  token_prefix: ekls_\n  lifetime: ends after 4 hours without use, and after 12 hours in all\n  used_by: browser console; sign-in with passkeys, Google or GitHub\nsummary: People sign in to the console (passkeys, Google, GitHub); ekl and coding agents use time-limited access tokens; network agents are called over OAuth 2.0 with PKCE and dynamic client registration.\n"
source_yaml_url: https://artifacts.apis.io/eukollab-ai/authentication/eukollab-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- MCP
- A2A
- Agent Marketplace
- Developer Tools
- Real Estate
---
