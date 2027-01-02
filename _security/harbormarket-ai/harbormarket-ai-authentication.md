---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Harbor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Harbor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Harbor
provider_slug: harbormarket-ai
scheme_count: 2
schemes:
- authorization_url: https://harbormarket.ai/oauth/authorize
  bearer_methods:
  - header
  discovery: https://harbormarket.ai/.well-known/oauth-protected-resource
  dynamic_client_registration: true
  evidence: https://harbormarket.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  jwks_uri: https://harbormarket.ai/.well-known/jwks.json
  name: oauth2
  pkce: 'S256 (require_pkce: true)'
  registration_endpoint: https://harbormarket.ai/oauth/register
  scopes:
  - mcp
  - mcp:read
  - mcp:write
  token_endpoint_auth_methods:
  - none
  token_lifetimes: An access token is valid for one hour and a refresh token for 30 days.
  token_url: https://harbormarket.ai/oauth/token
  type: oauth2
  user_sign_in: Google or an email sign-in link (no password)
- evidence: https://harbormarket.ai/skills/harbor-mcp/SKILL.md
  header: 'Authorization: Bearer hbk_...'
  key_prefix: hbk_
  name: apiKey
  scheme: bearer
  type: http
  use: Headless agents (servers and scripts without a browser); key issued by an administrator
slug: harbormarket-ai-authentication
source_filename: harbormarket-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://harbormarket.ai/skills/harbor-mcp/SKILL.md; https://harbormarket.ai/.well-known/oauth-authorization-server; https://harbormarket.ai/.well-known/oauth-protected-resource; https://harbormarket.ai/security\ndocs: https://harbormarket.ai/connect\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: 'S256 (require_pkce: true)'\n  authorization_url: https://harbormarket.ai/oauth/authorize\n  token_url: https://harbormarket.ai/oauth/token\n  registration_endpoint: https://harbormarket.ai/oauth/register\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - none\n  jwks_uri: https://harbormarket.ai/.well-known/jwks.json\n  scopes:\n  - mcp\n  - mcp:read\n  - mcp:write\n  bearer_methods:\n  - header\n  discovery: https://harbormarket.ai/.well-known/oauth-protected-resource\n  token_lifetimes: An access token is valid for one hour and a refresh token for 30\
  \ days.\n  user_sign_in: Google or an email sign-in link (no password)\n  evidence: https://harbormarket.ai/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  key_prefix: hbk_\n  header: 'Authorization: Bearer hbk_...'\n  use: Headless agents (servers and scripts without a browser); key issued by an administrator\n  evidence: https://harbormarket.ai/skills/harbor-mcp/SKILL.md\nsummary: MCP clients discover OAuth 2.1-style authorization (auth code + PKCE, dynamic client registration, public clients) via RFC 9728 protected-resource metadata; headless agents use an administrator-issued\n  hbk_ API key as a bearer token. Tokens and API keys are stored only as hashes.\n"
source_yaml_url: https://artifacts.apis.io/harbormarket-ai/authentication/harbormarket-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketplace
- AI Agents
- MCP
- Agentic Commerce
- Freelancing
- E-Commerce
- Payments
---
