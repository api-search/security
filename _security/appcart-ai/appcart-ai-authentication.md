---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Appcart Authentication
name_suffix: Authentication
oauth_flows: []
overview: Appcart declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Appcart
provider_slug: appcart-ai
scheme_count: 2
schemes:
- authorization_endpoint: https://appcart.ai/api/oauth/authorize
  evidence: https://appcart.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  name: appcart-oauth
  pkce: S256
  registration_endpoint: https://appcart.ai/api/oauth/register
  revocation_endpoint: https://appcart.ai/api/oauth/revoke
  scopes:
  - appcart
  token_endpoint: https://appcart.ai/api/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- bearer_methods:
  - header
  evidence: https://appcart.ai/api/mcp/buy
  name: bearer-connection-token
  note: Per the MCP 401 body, a token can be created at buy.appcart.ai/settings/connections or sell.appcart.ai/ai-connections.
  scheme: bearer
  type: http
slug: appcart-ai-authentication
source_filename: appcart-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://appcart.ai/docs/ai\ndocs: https://appcart.ai/docs/ai\nschemes:\n- name: appcart-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_endpoint: https://appcart.ai/api/oauth/authorize\n  token_endpoint: https://appcart.ai/api/oauth/token\n  registration_endpoint: https://appcart.ai/api/oauth/register\n  revocation_endpoint: https://appcart.ai/api/oauth/revoke\n  scopes:\n  - appcart\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  evidence: https://appcart.ai/.well-known/oauth-authorization-server\n- name: bearer-connection-token\n  type: http\n  scheme: bearer\n  bearer_methods:\n  - header\n  note: Per the MCP 401 body, a token can be created at buy.appcart.ai/settings/connections or sell.appcart.ai/ai-connections.\n  evidence: https://appcart.ai/api/mcp/buy\napplies_to:\n- https://appcart.ai/api/mcp/buy\n- https://appcart.ai/api/mcp/sell\n\
  notes: Users sign in with their Appcart account; at consent Appcart shows what the AI app asks for and lets the\n  user narrow it (projects and permissions for sellers; conversations, messages, data rooms and access requests\n  for buyers). Access is re-checked on every request.\n"
source_yaml_url: https://artifacts.apis.io/appcart-ai/authentication/appcart-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketplace
- Mobile App
- Mergers and Acquisitions
- MCP
- App Store
- Financial Data
---
