---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Luminik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Luminik declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Luminik
provider_slug: luminik-io
scheme_count: 1
schemes:
- applies_to: https://api.luminik.io/mcp
  authorization_url: https://luminik.authkit.app/oauth2/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://luminik.authkit.app
  name: Luminik OAuth (MCP)
  note: Per the MCP page, people sign in the way they sign in to Luminik (email code, Google, Microsoft or company SSO); the AI app acts with that person's role and admin-allowed scopes. No API keys exist.
  registration_endpoint: https://luminik.authkit.app/oauth2/register
  token_url: https://luminik.authkit.app/oauth2/token
  type: oauth2
slug: luminik-io-authentication
source_filename: luminik-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Luminik authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.luminik.io/mcp/\n- https://api.luminik.io/.well-known/oauth-protected-resource/mcp\n- https://luminik.authkit.app/.well-known/oauth-authorization-server\ndocs: https://www.luminik.io/mcp/\nschemes:\n- name: Luminik OAuth (MCP)\n  type: oauth2\n  applies_to: https://api.luminik.io/mcp\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  authorization_url: https://luminik.authkit.app/oauth2/authorize\n  token_url: https://luminik.authkit.app/oauth2/token\n  registration_endpoint: https://luminik.authkit.app/oauth2/register\n  issuer: https://luminik.authkit.app\n  bearer_methods:\n  - header\n  note: Per the MCP page, people sign in the way they sign in to Luminik (email code, Google, Microsoft or company SSO); the AI app acts with\n    that person's role and admin-allowed\
  \ scopes. No API keys exist.\n"
source_yaml_url: https://artifacts.apis.io/luminik-io/authentication/luminik-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Event Marketing
- Lead Capture
- Marketing Attribution
- CRM Integration
- Sales Engagement
- MCP
- B2B Marketing
---
