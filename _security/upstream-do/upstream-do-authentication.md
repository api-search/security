---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Upstream Authentication
name_suffix: Authentication
oauth_flows: []
overview: Upstream declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Upstream
provider_slug: upstream-do
scheme_count: 2
schemes:
- authorization_servers:
  - https://api.upstream.do/oauth
  bearer_methods_supported:
  - header
  description: The Upstream MCP server uses OAuth sign-in. You add https://api.upstream.do/mcp to your AI app, and the app sends you to Upstream to sign in and approve access. You never copy a token or a secret.
  discovery: https://api.upstream.do/.well-known/oauth-protected-resource/mcp
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  evidence: 'GET https://api.upstream.do/mcp -> 401, www-authenticate: Bearer scope="mcp:read mcp:write offline_access", resource_metadata="https://api.upstream.do/.well-known/oauth-protected-resource/mcp" (probed 2026-12-24); protected-resource metadata 200.'
  name: oauth2
  revocation: Every app you connect appears in Settings > AI apps and MCP > Connected apps in Upstream, with the permissions you gave it. Select Disconnect to revoke an app's access.
  scopes:
  - mcp:read
  - mcp:write
  - offline_access
  type: oauth2
- description: Use a personal access token only for scripts, the Upstream API, or MCP clients that can't sign in with OAuth.
  format: 'Authorization: Bearer <your-token>'
  guidance:
  - Only send a token in the Authorization header. Never put it in the server URL or in an install link.
  - Use one token per client or script so you can revoke each one on its own.
  header: Authorization
  issuance: In Upstream, go to Settings > API tokens. Select Create token and give it a name that says where you'll use it. Copy the token. It's shown only once.
  name: personal-access-token
  scheme: bearer
  type: http
slug: upstream-do-authentication
source_filename: upstream-do-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.upstream.do/authentication/\ndocs: https://docs.upstream.do/authentication/\nname: Upstream authentication\nnote: No OpenAPI is published; the profile is read from the authentication docs page and the live 401 challenge / protected-resource metadata of the documented MCP endpoint (GET only).\nschemes:\n- name: oauth2\n  type: oauth2\n  description: \"The Upstream MCP server uses OAuth sign-in. You add https://api.upstream.do/mcp to your AI app, and the app sends you to Upstream to sign in and approve access. You never copy a token or a secret.\"\n  authorization_servers:\n  - https://api.upstream.do/oauth\n  scopes:\n  - mcp:read\n  - mcp:write\n  - offline_access\n  bearer_methods_supported:\n  - header\n  dpop_signing_alg_values_supported: [EdDSA, ES256, ES512, PS256, RS256]\n  discovery: https://api.upstream.do/.well-known/oauth-protected-resource/mcp\n  evidence: 'GET https://api.upstream.do/mcp -> 401, www-authenticate:\
  \ Bearer scope=\"mcp:read mcp:write offline_access\", resource_metadata=\"https://api.upstream.do/.well-known/oauth-protected-resource/mcp\" (probed 2026-12-24); protected-resource metadata 200.'\n  revocation: \"Every app you connect appears in Settings > AI apps and MCP > Connected apps in Upstream, with the permissions you gave it. Select Disconnect to revoke an app's access.\"\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer <your-token>'\n  description: \"Use a personal access token only for scripts, the Upstream API, or MCP clients that can't sign in with OAuth.\"\n  issuance: \"In Upstream, go to Settings > API tokens. Select Create token and give it a name that says where you'll use it. Copy the token. It's shown only once.\"\n  guidance:\n  - Only send a token in the Authorization header. Never put it in the server URL or in an install link.\n  - Use one token per client or script so you can revoke each one\
  \ on its own.\n"
source_yaml_url: https://artifacts.apis.io/upstream-do/authentication/upstream-do-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Email
- Gmail
- Artificial Intelligence
- AI Agents
- Productivity
- Model Context Protocol
- Y Combinator
---
