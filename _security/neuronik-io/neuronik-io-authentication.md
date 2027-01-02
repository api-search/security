---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Neuronik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Neuronik declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Neuronik
provider_slug: neuronik-io
scheme_count: 2
schemes:
- applies_to: https://drop.neuronik.io/mcp
  evidence: https://drop.neuronik.io/.well-known/oauth-authorization-server (HTTP 200); /mcp answers 401 with WWW-Authenticate Bearer realm="OAuth"
  flows:
    authorizationCode:
      authorizationUrl: https://drop.neuronik.io/authorize
      refreshUrl: https://drop.neuronik.io/token
      tokenUrl: https://drop.neuronik.io/token
  name: drop OAuth
  pkce:
  - plain
  - S256
  registration_endpoint: https://drop.neuronik.io/register
  revocation_endpoint: https://drop.neuronik.io/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- applies_to: drop-upload CLI
  description: Generate an upload token in drop under Connect assistant (shown once); stored by the CLI in ~/.config/drop/config.json.
  evidence: https://github.com/neuronik-io/drop/blob/main/cli/README.md
  name: Upload token
  scheme: bearer
  type: http
slug: neuronik-io-authentication
source_filename: neuronik-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://drop.neuronik.io/.well-known/oauth-authorization-server\ndocs: https://github.com/neuronik-io/drop\nsummary: The drop MCP server is protected by OAuth 2.0 (authorization code + refresh token, PKCE, dynamic client registration); end users sign in with Google or an email magic link. The drop-upload CLI uses a per-user upload token generated in the drop app and sent as a Bearer token.\nschemes:\n- name: drop OAuth\n  type: oauth2\n  applies_to: https://drop.neuronik.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://drop.neuronik.io/authorize\n      tokenUrl: https://drop.neuronik.io/token\n      refreshUrl: https://drop.neuronik.io/token\n  registration_endpoint: https://drop.neuronik.io/register\n  revocation_endpoint: https://drop.neuronik.io/token\n  pkce: [plain, S256]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  evidence: https://drop.neuronik.io/.well-known/oauth-authorization-server\
  \ (HTTP 200); /mcp answers 401 with WWW-Authenticate Bearer realm=\"OAuth\"\n- name: Upload token\n  type: http\n  scheme: bearer\n  applies_to: drop-upload CLI\n  description: Generate an upload token in drop under Connect assistant (shown once); stored by the CLI in ~/.config/drop/config.json.\n  evidence: https://github.com/neuronik-io/drop/blob/main/cli/README.md\n"
source_yaml_url: https://artifacts.apis.io/neuronik-io/authentication/neuronik-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- AI Agents
- Web Publishing
- HTML
- Developer Tools
- Hosting
---
