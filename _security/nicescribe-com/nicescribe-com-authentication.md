---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for NiceScribe's Remote MCP server and official integrations. OAuth 2.1 with PKCE on a user's behalf; no API keys are documented, and browser session cookies are never accepted on /api/mcp.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NiceScribe Authentication
name_suffix: Authentication
oauth_flows: []
overview: NiceScribe declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NiceScribe
provider_slug: nicescribe-com
scheme_count: 1
schemes:
- authorization_server_metadata: https://nicescribe.com/.well-known/oauth-authorization-server/api/auth
  client_registration:
  - Client ID Metadata Documents (CIMD)
  - Dynamic Client Registration (DCR)
  evidence: Authenticate with NiceScribe using OAuth 2.1 with PKCE for AI assistants, coding agents, and apps.
  flows:
  - authorization_code
  issuer: https://nicescribe.com/api/auth
  name: OAuth 2.1
  pkce: required
  protected_resource_metadata: https://nicescribe.com/.well-known/oauth-protected-resource/api/mcp
  resource_indicators: RFC 8707 (tokens for https://nicescribe.com/api/mcp are accepted only on /api/mcp)
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - transcripts:read
  - transcripts:create
  type: oauth2
slug: nicescribe-com-authentication
source_filename: nicescribe-com-authentication.yml
source_heading: Authentication Profile
source_url: https://nicescribe.com/docs/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://nicescribe.com/docs/authentication\nsources:\n- https://nicescribe.com/docs/authentication\n- https://nicescribe.com/docs/mcp\ndescription: Authentication for NiceScribe's Remote MCP server and official integrations. OAuth 2.1 with PKCE on a user's behalf; no API keys are documented, and browser session cookies are never accepted on /api/mcp.\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Authenticate with NiceScribe using OAuth 2.1 with PKCE for AI assistants, coding agents, and apps.\n  flows:\n  - authorization_code\n  pkce: required\n  client_registration:\n  - Client ID Metadata Documents (CIMD)\n  - Dynamic Client Registration (DCR)\n  issuer: https://nicescribe.com/api/auth\n  authorization_server_metadata: https://nicescribe.com/.well-known/oauth-authorization-server/api/auth\n  protected_resource_metadata: https://nicescribe.com/.well-known/oauth-protected-resource/api/mcp\n  resource_indicators:\
  \ RFC 8707 (tokens for https://nicescribe.com/api/mcp are accepted only on /api/mcp)\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - transcripts:read\n  - transcripts:create\naccess_tiers:\n- tier: NiceScribe web app (browser session)\n  access: Full library access, not available on /api/mcp\n- tier: Official NiceScribe integrations (Adobe Express, Canva, Obsidian, n8n)\n  access: First-party verified OAuth 2.1 apps, scoped per integration; never edit, delete, share, or billing access\n- tier: Verified AI assistants via MCP (ChatGPT and Claude)\n  access: transcripts:read and transcripts:create\n- tier: Other MCP clients and third-party OAuth apps\n  access: transcripts:read only; requests for transcripts:create are narrowed to read-only during authorization\nrevocation: Settings → Connected apps → Disconnect; refresh and access tokens are revoked immediately and subsequent requests fail with HTTP 401.\ndocs: https://nicescribe.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/nicescribe-com/authentication/nicescribe-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Transcription
- Speech-to-Text
- Audio
- Video
- Subtitles
- Artificial Intelligence
- MCP
---
