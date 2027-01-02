---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Transcribe Video Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transcribe Video declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Transcribe Video
provider_slug: transcribevideo-net
scheme_count: 1
schemes:
- applies_to: https://transcribevideo.net/mcp
  authorization_endpoint: https://transcribevideo.net/api/auth/mcp/authorize
  bearer_methods:
  - header
  evidence: https://transcribevideo.net/.well-known/oauth-authorization-server
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://transcribevideo.net
  name: MCP OAuth 2.1 (authorization code + PKCE)
  registration_endpoint: https://transcribevideo.net/api/auth/mcp/register
  token_endpoint: https://transcribevideo.net/api/auth/mcp/token
  type: oauth2
slug: transcribevideo-net-authentication
source_filename: transcribevideo-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Transcribe Video authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://transcribevideo.net/mcp-server\ndocs: https://transcribevideo.net/mcp-server\nschemes:\n  - type: oauth2\n    name: MCP OAuth 2.1 (authorization code + PKCE)\n    applies_to: https://transcribevideo.net/mcp\n    issuer: https://transcribevideo.net\n    authorization_endpoint: https://transcribevideo.net/api/auth/mcp/authorize\n    token_endpoint: https://transcribevideo.net/api/auth/mcp/token\n    registration_endpoint: https://transcribevideo.net/api/auth/mcp/register\n    grant_types: [authorization_code, refresh_token]\n    bearer_methods: [header]\n    evidence: https://transcribevideo.net/.well-known/oauth-authorization-server\napi_keys: false\nnote: \"Docs: 'There are no API keys yet: every client signs in with OAuth.'\"\n"
source_yaml_url: https://artifacts.apis.io/transcribevideo-net/authentication/transcribevideo-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Transcription
- Video
- Audio
- Speech-to-Text
- Software-as-a-Service
---
