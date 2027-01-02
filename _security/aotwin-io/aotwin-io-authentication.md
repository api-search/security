---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AoTwin Authentication
name_suffix: Authentication
oauth_flows: []
overview: AoTwin declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AoTwin
provider_slug: aotwin-io
scheme_count: 1
schemes:
- applies_to: https://app.aotwin.io/mcp
  authorization_url: https://app.aotwin.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  registration_url: https://app.aotwin.io/oauth/register
  revocation_url: https://app.aotwin.io/oauth/revoke
  scopes:
  - read
  - write
  token_endpoint_auth_methods:
  - none
  token_url: https://app.aotwin.io/oauth/token
  type: oauth2
slug: aotwin-io-authentication
source_filename: aotwin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.aotwin.io/.well-known/oauth-authorization-server\ndocs: https://aotwin.io/docs/mcp.md\nsummary: The only public API surface is the remote MCP server at https://app.aotwin.io/mcp, protected by OAuth 2.x authorization code with PKCE (S256); public clients (token_endpoint_auth_method none),\n  dynamic client registration and client ID metadata documents are supported. There are no API keys (\"There is no key to copy\"). People sign in to the app with a one-time email link.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.aotwin.io/oauth/authorize\n  token_url: https://app.aotwin.io/oauth/token\n  registration_url: https://app.aotwin.io/oauth/register\n  revocation_url: https://app.aotwin.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported:\
  \ true\n  scopes:\n  - read\n  - write\n  bearer_methods:\n  - header\n  applies_to: https://app.aotwin.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/aotwin-io/authentication/aotwin-io-authentication.yml
summary_line: 1 scheme
tags:
- AI Agents
- Coding Agents
- Issue Tracking
- Jira
- Linear
- MCP
- Product Management
- Pull Requests
---
