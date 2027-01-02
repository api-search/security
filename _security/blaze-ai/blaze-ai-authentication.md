---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: probed
name: Blaze Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blaze declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Blaze
provider_slug: blaze-ai
scheme_count: 3
schemes:
- applies_to: https://dfy.blaze.ai/mcp
  authorization_server: https://dfy.blaze.ai
  bearer_methods:
  - header
  evidence: https://dfy.blaze.ai/.well-known/oauth-protected-resource
  flows:
  - authorization_code
  name: dfy-mcp-oauth
  pkce: true
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
- applies_to: https://app.blaze.ai/mcp ; https://api.blaze.ai/mcp
  authorization_endpoint: https://api.blaze.ai/oauth/authorize
  code_challenge_methods:
  - S256
  evidence: https://api.blaze.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  issuer: https://app.blaze.ai
  name: app-mcp-oauth
  pkce: true
  registration_endpoint: https://api.blaze.ai/oauth/clients
  revocation_endpoint: https://api.blaze.ai/oauth/revoke
  scopes:
  - mcp
  - offline_access
  token_endpoint: https://api.blaze.ai/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to: Blaze.ai Zapier integration (earlier Blaze app)
  evidence: https://help.blaze.ai/en/articles/9612604-connect-blaze-to-zapier
  name: zapier-workspace-api-key
  note: Your API Key belongs to the workspace. Used only to connect the Zapier app; no API reference is published.
  type: apiKey
slug: blaze-ai-authentication
source_filename: blaze-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://dfy.blaze.ai/.well-known/oauth-protected-resource ; https://api.blaze.ai/.well-known/oauth-authorization-server\n  ; https://www.blaze.ai/agents\ndocs: https://www.blaze.ai/agents\nsummary: 'OAuth 2.1 with PKCE for the remote MCP servers; clients register themselves (dynamic client registration).\n  There''s no API key: the first time your agent calls Blaze, you sign in to Blaze in your browser and approve it.'\nschemes:\n- name: dfy-mcp-oauth\n  type: oauth2\n  applies_to: https://dfy.blaze.ai/mcp\n  flows:\n  - authorization_code\n  pkce: true\n  authorization_server: https://dfy.blaze.ai\n  scopes:\n  - mcp:read\n  - mcp:write\n  bearer_methods:\n  - header\n  evidence: https://dfy.blaze.ai/.well-known/oauth-protected-resource\n- name: app-mcp-oauth\n  type: oauth2\n  applies_to: https://app.blaze.ai/mcp ; https://api.blaze.ai/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: true\n  code_challenge_methods:\n\
  \  - S256\n  issuer: https://app.blaze.ai\n  authorization_endpoint: https://api.blaze.ai/oauth/authorize\n  token_endpoint: https://api.blaze.ai/oauth/token\n  revocation_endpoint: https://api.blaze.ai/oauth/revoke\n  registration_endpoint: https://api.blaze.ai/oauth/clients\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  scopes:\n  - mcp\n  - offline_access\n  evidence: https://api.blaze.ai/.well-known/oauth-authorization-server\n- name: zapier-workspace-api-key\n  type: apiKey\n  applies_to: Blaze.ai Zapier integration (earlier Blaze app)\n  note: Your API Key belongs to the workspace. Used only to connect the Zapier app; no API reference is published.\n  evidence: https://help.blaze.ai/en/articles/9612604-connect-blaze-to-zapier\n"
source_yaml_url: https://artifacts.apis.io/blaze-ai/authentication/blaze-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Marketing
- Social Media
- Artificial Intelligence
- MCP
- Content Generation
- Small Business
- SEO
---
