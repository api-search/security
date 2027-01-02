---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Emblem Studio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Emblem Studio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Emblem Studio
provider_slug: emblemstudio-ai
scheme_count: 2
schemes:
- applies_to: https://emblemstudio.ai/mcp/strategist
  flows:
    authorizationCode:
      authorizationUrl: https://emblemstudio.ai/oauth/authorize
      refresh: true
      scopes:
      - mcp:use
      tokenUrl: https://emblemstudio.ai/oauth/token
  issuer: https://emblemstudio.ai
  name: oauth2
  pkce: S256
  registration_endpoint: https://emblemstudio.ai/oauth/register
  type: oauth2
- description: 'Clients that cannot sign in can send a per-user key from Account settings in the dashboard instead: Authorization: Bearer <token>.'
  name: per-user-key
  scheme: bearer
  type: http
  where: 'Account settings > Connect your AI > Advanced: use a key instead'
slug: emblemstudio-ai-authentication
source_filename: emblemstudio-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://emblemstudio.ai/.well-known/oauth-authorization-server (HTTP 200); https://emblemstudio.ai/.well-known/oauth-protected-resource/mcp/strategist (HTTP 200); https://emblemstudio.ai/.well-known/mcp.json\n  authentication block; https://emblemstudio.ai/mcp\ndocs: https://emblemstudio.ai/mcp\nsummary: The MCP server is the only programmatic surface. OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration, discovered from the 401 on the endpoint per the MCP authorization\n  spec; or a per-user key for clients that cannot open a sign-in page.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://emblemstudio.ai/oauth/authorize\n      tokenUrl: https://emblemstudio.ai/oauth/token\n      refresh: true\n      scopes:\n      - mcp:use\n  pkce: S256\n  registration_endpoint: https://emblemstudio.ai/oauth/register\n  issuer: https://emblemstudio.ai\n  applies_to:\
  \ https://emblemstudio.ai/mcp/strategist\n- name: per-user-key\n  type: http\n  scheme: bearer\n  description: 'Clients that cannot sign in can send a per-user key from Account settings in the dashboard instead: Authorization: Bearer <token>.'\n  where: 'Account settings > Connect your AI > Advanced: use a key instead'\n"
source_yaml_url: https://artifacts.apis.io/emblemstudio-ai/authentication/emblemstudio-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Popups
- Opt-in Forms
- Lead Capture
- A/B Testing
- Surveys
- Marketing
- WordPress
- MCP
---
