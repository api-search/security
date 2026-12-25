---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LFCarry Authentication
name_suffix: Authentication
oauth_flows: []
overview: LFCarry declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LFCarry
provider_slug: lfcarry
scheme_count: 2
schemes:
- applies_to: reading tools (list_games, get_game_services, find_services, get_offer, search_guides, read_guide, apex_player_stats, apex_ranked_snapshot, find_lfg_communities, list_pro_players, weekly_reset, talk_to_lfcarry)
  description: Authentication — Optional. The reading tools need no token.
  name: none
  type: none
- applies_to: signed-in tools (whoami, start_conversation, get_replies, send_message, pay_offer, my_orders)
  authorization_server_metadata: https://lfcarry.com/.well-known/oauth-authorization-server
  bearer_format: 'Authorization: Bearer'
  client_types: public clients only
  dynamic_client_registration: https://lfcarry.com/api/oauth/register
  failure: '401 with WWW-Authenticate: Bearer resource_metadata=..., scope="chat orders" and JSON-RPC error -32001; token missing a scope answers 403'
  flows:
    authorizationCode:
      authorizationUrl: https://lfcarry.com/oauth/authorize
      refreshUrl: https://lfcarry.com/api/oauth/token
      scopes:
      - profile
      - chat
      - orders
      tokenUrl: https://lfcarry.com/api/oauth/token
  in: header
  lifetimes:
    access_token: up to 24 hours (shorter when the LFcarry session behind it ends sooner)
    authorization_code: 5 minutes
    refresh_token: 30 days from the first sign-in; rotates on every use
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://lfcarry.com/.well-known/oauth-protected-resource
  resource_indicator: https://lfcarry.com/api/mcp
  token_endpoint_auth_method: none
  type: oauth2
  user_sign_in: e-mail or phone code on lfcarry.com (no password)
slug: lfcarry-authentication
source_filename: lfcarry-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://lfcarry.com/developers/mcp.md\ndocs: https://lfcarry.com/developers/mcp\nnote: LFcarry publishes no OpenAPI; the only developer surface is the remote MCP server at https://lfcarry.com/api/mcp. Twelve reading tools need no token; six signed-in tools need an OAuth 2.1 bearer token.\nschemes:\n- name: none\n  type: none\n  applies_to: reading tools (list_games, get_game_services, find_services, get_offer, search_guides, read_guide, apex_player_stats, apex_ranked_snapshot, find_lfg_communities, list_pro_players, weekly_reset, talk_to_lfcarry)\n  description: \"Authentication — Optional. The reading tools need no token.\"\n- name: oauth2\n  type: oauth2\n  in: header\n  bearer_format: 'Authorization: Bearer'\n  applies_to: signed-in tools (whoami, start_conversation, get_replies, send_message, pay_offer, my_orders)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://lfcarry.com/oauth/authorize\n      tokenUrl:\
  \ https://lfcarry.com/api/oauth/token\n      refreshUrl: https://lfcarry.com/api/oauth/token\n      scopes: [profile, chat, orders]\n  pkce: S256\n  dynamic_client_registration: https://lfcarry.com/api/oauth/register\n  token_endpoint_auth_method: none\n  client_types: public clients only\n  resource_indicator: https://lfcarry.com/api/mcp\n  protected_resource_metadata: https://lfcarry.com/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://lfcarry.com/.well-known/oauth-authorization-server\n  lifetimes:\n    authorization_code: 5 minutes\n    access_token: up to 24 hours (shorter when the LFcarry session behind it ends sooner)\n    refresh_token: 30 days from the first sign-in; rotates on every use\n  user_sign_in: e-mail or phone code on lfcarry.com (no password)\n  failure: \"401 with WWW-Authenticate: Bearer resource_metadata=..., scope=\\\"chat orders\\\" and JSON-RPC error -32001; token missing a scope answers 403\"\n"
source_yaml_url: https://artifacts.apis.io/lfcarry/authentication/lfcarry-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gaming
- Game Boosting
- Coaching
- Marketplace
- Esports
- Y Combinator
---
