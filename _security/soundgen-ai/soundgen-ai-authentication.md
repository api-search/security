---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SoundGen Authentication
name_suffix: Authentication
oauth_flows: []
overview: SoundGen declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SoundGen
provider_slug: soundgen-ai
scheme_count: 2
schemes:
- applies_to: REST API (https://soundgen.ai/api/api-v1) and MCP server (any client that does not use MCP sign-in)
  description: Most endpoints require an API key in the Authorization header. Keys are created in Settings → Integrations → API Keys, which asks for your current password and announces every new key by email. A key is shown once because SoundGen stores only its SHA-256. Deleting a key revokes it at once.
  header: 'Authorization: Bearer YOUR_API_KEY'
  in: header
  key_prefix: sgk_
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to: MCP server https://soundgen.ai/api/mcp-server
  description: Clients that support MCP sign-in (claude.ai, Claude Desktop, Claude Code) connect with just the URL and sign in. The connection then shows under Settings → Integrations, where you can revoke it. The changelog (2026.12.10) says sign-in follows RFC 9207.
  flow: authorizationCode (OAuth 2.1 with PKCE)
  name: mcpOAuth
  type: oauth2
slug: soundgen-ai-authentication
source_filename: soundgen-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://soundgen.ai/api\ndocs: https://soundgen.ai/api\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: 'Authorization: Bearer YOUR_API_KEY'\n  key_prefix: sgk_\n  applies_to: REST API (https://soundgen.ai/api/api-v1) and MCP server (any client that does not use MCP sign-in)\n  description: Most endpoints require an API key in the Authorization header. Keys are created in Settings → Integrations → API Keys, which asks for your current password and announces every new key by email. A key is shown once because SoundGen stores only its SHA-256. Deleting a key revokes it at once.\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode (OAuth 2.1 with PKCE)\n  applies_to: MCP server https://soundgen.ai/api/mcp-server\n  description: Clients that support MCP sign-in (claude.ai, Claude Desktop, Claude Code) connect with just the URL and sign in. The connection then shows under Settings\
  \ → Integrations, where you can revoke it. The changelog (2026.12.10) says sign-in follows RFC 9207.\npublic_endpoints: [GET /sounds, GET /genres, GET /stats, GET /projects, GET /voices]\nprotected_endpoints_examples: [POST /generate, POST /stems, POST /clone, POST /synthesize, GET /generations]\nerrors:\n- {code: UNAUTHORIZED, status: 401, meaning: Missing or invalid API key}\n- {code: INVALID_API_KEY, status: 401, meaning: The sgk_ key is unknown or was deleted}\n- {code: FORBIDDEN, status: 403, meaning: API key lacks required permissions}\nnote: The docs publish no OAuth scope list, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/soundgen-ai/authentication/soundgen-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Music Generation
- Audio
- Generative AI
- DAW
- Sound Effects
- MCP
---
