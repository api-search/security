---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Split the Tab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Split the Tab declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Split the Tab
provider_slug: splitthetab-ai
scheme_count: 3
schemes:
- applies_to: https://splitthetab.ai/api/mcp/account
  authorization_endpoint: https://splitthetab.ai/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://splitthetab.ai
  name: oauth2
  registration_endpoint: https://splitthetab.ai/api/oauth/register
  response_types:
  - code
  scopes:
  - bills
  - offline_access
  source: https://splitthetab.ai/.well-known/oauth-authorization-server
  token_endpoint: https://splitthetab.ai/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://splitthetab.ai/api/mcp/account
  description: If Muse asks for an API key instead, create a connection key on your Split the Tab profile page while signed in, and paste it into Muse's secure prompt, not into the chat.
  name: connection-key
  source: https://splitthetab.ai/assistants
  type: apiKey
- description: Users sign in to their Split the Tab account with a one-time code sent by email; only a hashed copy of the code is stored.
  name: email-one-time-code
  source: https://splitthetab.ai/privacy
  type: other
slug: splitthetab-ai-authentication
source_filename: splitthetab-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://splitthetab.ai/.well-known/oauth-authorization-server\n- https://splitthetab.ai/.well-known/oauth-protected-resource\n- https://splitthetab.ai/assistants\ndocs: https://splitthetab.ai/assistants\nsummary: The MCP connector is an OAuth 2.0 protected resource. Assistants register dynamically, use the authorization code grant with PKCE (S256) as public clients, and the user signs in with an emailed one-time code. Bill links themselves need no account.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://splitthetab.ai/api/mcp/account\n  issuer: https://splitthetab.ai\n  authorization_endpoint: https://splitthetab.ai/oauth/authorize\n  token_endpoint: https://splitthetab.ai/api/oauth/token\n  registration_endpoint: https://splitthetab.ai/api/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [none]\n\
  \  bearer_methods: [header]\n  scopes: [bills, offline_access]\n  source: https://splitthetab.ai/.well-known/oauth-authorization-server\n- name: connection-key\n  type: apiKey\n  applies_to: https://splitthetab.ai/api/mcp/account\n  description: 'If Muse asks for an API key instead, create a connection key on your Split the Tab profile page while signed in, and paste it into Muse''s secure prompt, not into the chat.'\n  source: https://splitthetab.ai/assistants\n- name: email-one-time-code\n  type: other\n  description: Users sign in to their Split the Tab account with a one-time code sent by email; only a hashed copy of the code is stored.\n  source: https://splitthetab.ai/privacy\n"
source_yaml_url: https://artifacts.apis.io/splitthetab-ai/authentication/splitthetab-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Bill Splitting
- Payments
- Receipts
- Consumer
- MCP
- AI Assistant
- Restaurant
---
