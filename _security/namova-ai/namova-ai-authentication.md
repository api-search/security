---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Namova Authentication
name_suffix: Authentication
oauth_flows: []
overview: Namova declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Namova
provider_slug: namova-ai
scheme_count: 1
schemes:
- applies_to: https://namova.ai/mcp
  authorization_url: https://namova.ai/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  description: 'OAuth 2.1 with PKCE (S256). Supports Dynamic Client Registration and Client ID Metadata Documents. Public clients (token_endpoint_auth_methods_supported: none). Bearer token in the Authorization header.'
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://namova.ai
  name: NamovaOAuth
  registration_url: https://namova.ai/oauth/register
  revocation_url: https://namova.ai/oauth/revoke
  scopes:
  - namova.read
  token_url: https://namova.ai/oauth/token
  type: oauth2
slug: namova-ai-authentication
source_filename: namova-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://namova.ai/.well-known/oauth-authorization-server\n- https://namova.ai/.well-known/oauth-protected-resource\n- https://github.com/MoScaleAI/namova-mcp\ndocs: https://namova.ai/connect/\nschemes:\n- name: NamovaOAuth\n  type: oauth2\n  applies_to: https://namova.ai/mcp\n  description: 'OAuth 2.1 with PKCE (S256). Supports Dynamic Client Registration and Client ID Metadata Documents. Public clients (token_endpoint_auth_methods_supported: none). Bearer token in the Authorization header.'\n  issuer: https://namova.ai\n  authorization_url: https://namova.ai/oauth/authorize\n  token_url: https://namova.ai/oauth/token\n  registration_url: https://namova.ai/oauth/register\n  revocation_url: https://namova.ai/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  code_challenge_methods:\n  - S256\n  scopes:\n  - namova.read\n  bearer_methods:\n  - header\nsummary:\n  schemes: 1\n  oauth2: true\n  api_key:\
  \ false\n  note: Namova offers no separate REST API (privacy policy); the only machine surface is the OAuth-protected remote MCP server. Users sign in with their Namova email and an emailed code (or password), then approve read access.\n"
source_yaml_url: https://artifacts.apis.io/namova-ai/authentication/namova-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- Marketing
- MCP
- Local Business
- SEO
---
