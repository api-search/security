---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Polymet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Polymet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Polymet
provider_slug: polymet
scheme_count: 1
schemes:
- authorization_endpoint: https://signin.polymet.ai/oauth2/authorize
  authorization_server: https://signin.polymet.ai
  client_id_metadata_document_supported: true
  code_challenge_methods_supported:
  - S256
  description: Browser sign-in to a Polymet account on first use; no API key.
  discovery:
  - https://polymet.ai/.well-known/oauth-protected-resource
  - https://polymet.ai/.well-known/oauth-authorization-server
  grant_types_supported:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: oauth
  quote: 'Leave any API key or token field empty. Polymet has no key to paste: your agent opens a browser window, and you sign in to Polymet there.'
  registration_endpoint: https://signin.polymet.ai/oauth2/register
  scopes_supported:
  - email
  - offline_access
  - openid
  - profile
  surface: Polymet MCP Server (https://polymet.ai/api/mcp)
  token_endpoint: https://signin.polymet.ai/oauth2/token
  type: oauth2
slug: polymet-authentication
source_filename: polymet-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.polymet.ai/mcp/overview
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.polymet.ai/mcp/overview\ndocs: https://docs.polymet.ai/mcp/overview\nschemes:\n- name: oauth\n  type: oauth2\n  surface: Polymet MCP Server (https://polymet.ai/api/mcp)\n  description: Browser sign-in to a Polymet account on first use; no API key.\n  quote: 'Leave any API key or token field empty. Polymet has no key to paste: your agent opens a browser window, and you sign in to Polymet there.'\n  authorization_server: https://signin.polymet.ai\n  authorization_endpoint: https://signin.polymet.ai/oauth2/authorize\n  token_endpoint: https://signin.polymet.ai/oauth2/token\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  code_challenge_methods_supported:\n  - S256\n  scopes_supported:\n  - email\n  - offline_access\n  - openid\n  - profile\n  client_id_metadata_document_supported: true\n  registration_endpoint:\
  \ https://signin.polymet.ai/oauth2/register\n  discovery:\n  - https://polymet.ai/.well-known/oauth-protected-resource\n  - https://polymet.ai/.well-known/oauth-authorization-server\nsummary: The only programmatic surface is the remote MCP server, authenticated by browser sign-in (OAuth, per the ChatGPT setup step \"choose OAuth\"). Account sign-in goes through WorkOS (Google, email code;\n  SSO and SAML on Enterprise).\nsources:\n- https://docs.polymet.ai/mcp/overview\n- https://docs.polymet.ai/academy/security\n- https://polymet.ai/.well-known/oauth-protected-resource\n- https://polymet.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/polymet/authentication/polymet-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Design
- Prototyping
- App Builder
- MCP
- Design Systems
- No-Code
---
