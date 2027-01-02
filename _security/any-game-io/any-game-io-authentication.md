---
anonymous_access: false
api_key_in: []
api_specs:
- filename: any-game-io-openapi-generated.yml
  format: yaml
  label: any-game Runtime HTTP API
  slug: any-game-runtime-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/any-game-io/openapi/_ae-authored/any-game-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: any-game Authentication
name_suffix: Authentication
oauth_flows: []
overview: any-game declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: any-game
provider_slug: any-game-io
scheme_count: 3
schemes:
- authorization_server: https://plentiful-giraffe-55.authkit.app
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: MCP OAuth
  pkce: S256
  resource_metadata: https://api.any-game.io/.well-known/oauth-protected-resource
  scopes:
  - email
  - offline_access
  - openid
  - profile
  surface: https://api.any-game.io/mcp
  type: oauth2
- env_var: ANY_GAME_TOKEN
  format: agd_ followed by 40 letters and digits
  issued_at: https://id.any-game.io/developers/tokens
  name: Deploy token
  note: Scoped to one game or all games; expires after 7, 30, 90 (default) days, a year, or never; cannot create games, change visibility/embeds or mint tokens.
  scheme: bearer
  surface: https://api.any-game.io/mcp and the any-game CLI
  type: http
- docs: https://any-game.io/docs/api/http#the-player-header
  in: header
  name: Player header
  param: x-player
  surface: https://{slug}.any-game.app/api/*
  type: apiKey
slug: any-game-io-authentication
source_filename: any-game-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://any-game.io/docs/mcp#signing-in; https://any-game.io/docs/cli; https://any-game.io/docs/api/http; https://api.any-game.io/.well-known/oauth-protected-resource\ndocs: https://any-game.io/docs/mcp#signing-in\nsummary: Developers sign in to the MCP server with OAuth 2.1 (WorkOS AuthKit authorization server, PKCE S256, dynamic client registration); headless clients use a deploy token as a Bearer header. The per-game\n  runtime HTTP API identifies players with an x-player header (a per-device secret), with optional any-game account sign-in.\nschemes:\n- name: MCP OAuth\n  type: oauth2\n  surface: https://api.any-game.io/mcp\n  authorization_server: https://plentiful-giraffe-55.authkit.app\n  resource_metadata: https://api.any-game.io/.well-known/oauth-protected-resource\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n\
  \  pkce: S256\n  scopes:\n  - email\n  - offline_access\n  - openid\n  - profile\n- name: Deploy token\n  type: http\n  scheme: bearer\n  surface: https://api.any-game.io/mcp and the any-game CLI\n  format: agd_ followed by 40 letters and digits\n  issued_at: https://id.any-game.io/developers/tokens\n  env_var: ANY_GAME_TOKEN\n  note: Scoped to one game or all games; expires after 7, 30, 90 (default) days, a year, or never; cannot create games, change visibility/embeds or mint tokens.\n- name: Player header\n  type: apiKey\n  in: header\n  param: x-player\n  surface: https://{slug}.any-game.app/api/*\n  docs: https://any-game.io/docs/api/http#the-player-header\n"
source_yaml_url: https://artifacts.apis.io/any-game-io/authentication/any-game-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Games
- Multiplayer
- Game Hosting
- Browser Games
- MCP
- AI Agents
- Leaderboards
- Voice Chat
---
