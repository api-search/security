---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Toplinery Authentication
name_suffix: Authentication
oauth_flows: []
overview: Toplinery declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Toplinery
provider_slug: singify-net
scheme_count: 1
schemes:
- applies_to: https://singify.net/mcp
  bearer_methods:
  - header
  client_registration:
  - client_id_metadata_document
  - dynamic_client_registration
  evidence: https://singify.net/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://singify.net/api/auth/mcp/authorize
      pkce: S256
      refreshUrl: https://singify.net/api/auth/mcp/token
      tokenUrl: https://singify.net/api/auth/mcp/token
  name: oauth2
  openIdConnect: true
  registration_endpoint: https://singify.net/api/auth/mcp/register
  revocation_endpoint: https://singify.net/api/auth/mcp/revoke
  token_audience: https://singify.net/mcp
  type: oauth2
slug: singify-net-authentication
source_filename: singify-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://singify.net/mcp-server.md\ndocs: https://singify.net/mcp-server\nname: Toplinery authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://singify.net/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://singify.net/api/auth/mcp/authorize\n      tokenUrl: https://singify.net/api/auth/mcp/token\n      refreshUrl: https://singify.net/api/auth/mcp/token\n      pkce: S256\n  openIdConnect: true\n  bearer_methods: [header]\n  client_registration: [client_id_metadata_document, dynamic_client_registration]\n  registration_endpoint: https://singify.net/api/auth/mcp/register\n  revocation_endpoint: https://singify.net/api/auth/mcp/revoke\n  token_audience: https://singify.net/mcp\n  evidence: https://singify.net/.well-known/oauth-authorization-server\napi_keys: false\napi_keys_note: \"API keys are not offered: each client signs in through OAuth, and Claude, ChatGPT, Cursor, VS Code, Codex\
  \ and Windsurf all support it.\"\nnon_interactive: false\n"
source_yaml_url: https://artifacts.apis.io/singify-net/authentication/singify-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Music
- Audio
- Artificial Intelligence
- Voice
- MCP
- Songwriting
---
