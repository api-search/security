---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hospitality Radar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hospitality Radar declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Hospitality Radar
provider_slug: hospitalityradar-io
scheme_count: 2
schemes:
- authorization_url: https://hospitalityradar.com/oauth/authorize
  evidence: https://hospitalityradar.com/.well-known/oauth-authorization-server
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration_url: https://hospitalityradar.com/oauth/register
  scopes:
  - radar
  token_url: https://hospitalityradar.com/oauth/token
  type: oauth2
- description: 'For Grok and tools without sign-in, create an API key in your account and send it as the header Authorization: Bearer <your key>. Keys are per person and revocable in the account.'
  evidence: https://hospitalityradar.com/ai-access
  header: Authorization
  in: header
  name: apiKey
  scheme: bearer
  type: http
slug: hospitalityradar-io-authentication
source_filename: hospitalityradar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hospitalityradar.com/ai-access\ndocs: https://hospitalityradar.com/ai-access\nsummary: The only programmatic surface is the remote MCP server. Claude and ChatGPT connect through OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration; other clients send a per-user API key as a Bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://hospitalityradar.com/oauth/authorize\n  token_url: https://hospitalityradar.com/oauth/token\n  registration_url: https://hospitalityradar.com/oauth/register\n  pkce: S256\n  scopes:\n  - radar\n  evidence: https://hospitalityradar.com/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'For Grok and tools without sign-in, create an API key in your account and send it as the header Authorization: Bearer <your key>. Keys are\
  \ per person and revocable in the account.'\n  evidence: https://hospitalityradar.com/ai-access\n"
source_yaml_url: https://artifacts.apis.io/hospitalityradar-io/authentication/hospitalityradar-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Hospitality
- Hotels
- Construction
- Market Intelligence
- Sales Intelligence
- MCP
- AI Agents
---
