---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Satsuma AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Satsuma AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Satsuma AI
provider_slug: satsuma-ai
scheme_count: 2
schemes:
- applies_to: https://satsuma-mcp.platform.satsuma.ai/mcp
  authorizationUrl: https://supabase-platform.satsuma.ai/auth/v1/oauth/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://supabase-platform.satsuma.ai/auth/v1
  name: satsumaPlatformOAuth
  note: Read from published discovery metadata only; no auth endpoint was called.
  pkce:
  - S256
  registrationUrl: https://supabase-platform.satsuma.ai/auth/v1/oauth/clients/register
  scopes:
  - openid
  - email
  tokenUrl: https://supabase-platform.satsuma.ai/auth/v1/oauth/token
  type: oauth2
- applies_to: https://docs.satsuma.ai/mcp
  name: none
  type: none
slug: satsuma-ai-authentication
source_filename: satsuma-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://satsuma-mcp.platform.satsuma.ai/.well-known/oauth-protected-resource/mcp\n- https://satsuma-mcp.platform.satsuma.ai/.well-known/oauth-authorization-server\n- https://github.com/satsuma-ai/satsuma-platform-mcp\ndocs: https://github.com/satsuma-ai/satsuma-platform-mcp\nsummary: 'The Satsuma Platform MCP server is an OAuth 2.0 protected resource (RFC 9728 metadata) whose authorization server is a Supabase Auth instance at supabase-platform.satsuma.ai: authorization code + refresh token grants, PKCE S256, dynamic client registration. The documentation MCP server is anonymous.'\nschemes:\n- name: satsumaPlatformOAuth\n  type: oauth2\n  flow: authorizationCode\n  applies_to: https://satsuma-mcp.platform.satsuma.ai/mcp\n  issuer: https://supabase-platform.satsuma.ai/auth/v1\n  authorizationUrl: https://supabase-platform.satsuma.ai/auth/v1/oauth/authorize\n  tokenUrl: https://supabase-platform.satsuma.ai/auth/v1/oauth/token\n\
  \  registrationUrl: https://supabase-platform.satsuma.ai/auth/v1/oauth/clients/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  scopes:\n  - openid\n  - email\n  note: Read from published discovery metadata only; no auth endpoint was called.\n- name: none\n  type: none\n  applies_to: https://docs.satsuma.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/satsuma-ai/authentication/satsuma-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- MCP apps
- AI Agents
- WebMCP
- Connectors
- Developer Tools
---
