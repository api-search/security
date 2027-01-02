---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DataSnack Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataSnack declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DataSnack
provider_slug: datasnack-ai
scheme_count: 2
schemes:
- authorization_url: https://datasnack.ai/oauth/authorize
  discovery: https://datasnack.ai/.well-known/oauth-authorization-server
  evidence: probed well-known metadata (HTTP 200) + docs
  flows:
  - authorization_code
  - refresh_token
  name: OAuth 2.0 authorization code with PKCE (connector sign-in)
  pkce: S256
  protected_resource: https://datasnack.ai/.well-known/oauth-protected-resource/mcp
  registration_url: https://datasnack.ai/oauth/register
  revocation_url: https://datasnack.ai/oauth/revoke
  token_endpoint_auth_methods:
  - none
  token_url: https://datasnack.ai/oauth/token
  type: oauth2
  used_by: Claude apps and Cowork, ChatGPT custom MCP server ("OAuth for authentication")
- evidence: 'claude mcp add --transport http datasnack https://datasnack.ai/mcp --header "Authorization: Bearer YOUR_KEY"'
  format: Bearer YOUR_KEY
  header: Authorization
  in: header
  issued_at: https://datasnack.ai/app/settings
  name: API key as bearer token
  scheme: bearer
  type: http
  used_by: Claude Code, Codex and other clients
slug: datasnack-ai-authentication
source_filename: datasnack-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://datasnack.ai/docs\ndocs: https://datasnack.ai/docs\nsurface: MCP server https://datasnack.ai/mcp\nschemes:\n- type: oauth2\n  name: OAuth 2.0 authorization code with PKCE (connector sign-in)\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://datasnack.ai/oauth/authorize\n  token_url: https://datasnack.ai/oauth/token\n  registration_url: https://datasnack.ai/oauth/register\n  revocation_url: https://datasnack.ai/oauth/revoke\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  discovery: https://datasnack.ai/.well-known/oauth-authorization-server\n  protected_resource: https://datasnack.ai/.well-known/oauth-protected-resource/mcp\n  used_by: Claude apps and Cowork, ChatGPT custom MCP server (\"OAuth for authentication\")\n  evidence: probed well-known metadata (HTTP 200) + docs\n- type: http\n  scheme: bearer\n  name: API key as bearer token\n  in: header\n  header: Authorization\n\
  \  format: Bearer YOUR_KEY\n  issued_at: https://datasnack.ai/app/settings\n  used_by: Claude Code, Codex and other clients\n  evidence: 'claude mcp add --transport http datasnack https://datasnack.ai/mcp --header \"Authorization: Bearer YOUR_KEY\"'\nidentity_providers:\n- Google (Firebase Authentication)\n- Apple\n- email and password\nnote: Accounts are by invitation; access must be requested first (https://datasnack.ai/request). Tokens are kept \"until they\n  expire or you revoke the sign-in on Settings\" (privacy policy).\n"
source_yaml_url: https://artifacts.apis.io/datasnack-ai/authentication/datasnack-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Knowledge Sharing
- Privacy
- Networks
---
