---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Agami AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agami AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Agami AI
provider_slug: agami-ai
scheme_count: 1
schemes:
- applies_to: https://public.agami.ai/mcp
  authorization_url: https://public.agami.ai/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_url: https://public.agami.ai/oauth/register
  token_url: https://public.agami.ai/oauth/token
  type: oauth2
slug: agami-ai-authentication
source_filename: agami-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://public.agami.ai/.well-known/oauth-protected-resource; https://public.agami.ai/.well-known/oauth-authorization-server; https://www.agami.ai/demo/connect/claude/\ndocs: https://www.agami.ai/demo/connect/claude/\nsummary: 'The remote MCP server is an OAuth 2.0 protected resource (RFC 9728) whose authorization server is public.agami.ai: authorization code + refresh token grants, PKCE S256, dynamic client registration, bearer token in the Authorization header. End users sign in with Google or Microsoft; no API key. The local stdio server uses the database credentials of the local profile.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://public.agami.ai/oauth/authorize\n  token_url: https://public.agami.ai/oauth/token\n  registration_url: https://public.agami.ai/oauth/register\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  bearer_methods:\n  -\
  \ header\n  applies_to: https://public.agami.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/agami-ai/authentication/agami-ai-authentication.yml
summary_line: 1 scheme
tags:
- Semantic Layer
- Data Governance
- AI Integration
- MCP Server
- Enterprise Analytics
- AI Trust
---
