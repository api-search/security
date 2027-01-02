---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AI Storybook Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Storybook declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AI Storybook
provider_slug: aistorybook-ai
scheme_count: 1
schemes:
- applies_to: https://aistorybook.ai/mcp
  authorization_url: https://aistorybook.ai/api/auth/mcp/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://aistorybook.ai
  name: oauth2
  note: Endpoints read from the published authorization-server metadata; none were called.
  pkce: S256
  registration_url: https://aistorybook.ai/api/auth/mcp/register
  revocation_url: https://aistorybook.ai/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://aistorybook.ai/api/auth/mcp/token
  type: oauth2
slug: aistorybook-ai-authentication
source_filename: aistorybook-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aistorybook.ai/.well-known/oauth-authorization-server\ndocs: https://aistorybook.ai/mcp-server\nsummary: The only programmatic surface is the remote MCP server at https://aistorybook.ai/mcp, protected by OAuth\n  2.1 (authorization code + PKCE S256, consent screen). Clients discover the authorization server from the protected-resource\n  metadata after a 401, register via Client ID Metadata Document or dynamic client registration, and receive a bearer\n  token scoped to https://aistorybook.ai/mcp only, refreshed automatically and revocable by the user.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  bearer_methods:\n  - header\n  issuer: https://aistorybook.ai\n  authorization_url: https://aistorybook.ai/api/auth/mcp/authorize\n  token_url: https://aistorybook.ai/api/auth/mcp/token\n  registration_url: https://aistorybook.ai/api/auth/mcp/register\n  revocation_url: https://aistorybook.ai/api/auth/mcp/revoke\n\
  \  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  applies_to: https://aistorybook.ai/mcp\n  note: Endpoints read from the published authorization-server metadata; none were called.\n"
source_yaml_url: https://artifacts.apis.io/aistorybook-ai/authentication/aistorybook-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Children's Books
- Storytelling
- Image Generation
- Text-to-Speech
- MCP
- Education
---
