---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hirelabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hirelabs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hirelabs
provider_slug: hirelabs-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  evidence:
  - https://hirelabs.io/.well-known/oauth-authorization-server
  - https://hirelabs.io/.well-known/oauth-protected-resource/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://hirelabs.io/authorize
      refreshUrl: https://hirelabs.io/token
      scopes:
        chat:write: Start chats and send messages for you
        match:run: Run AI searches for your roles (they use your plan's searches)
        roles:write: Add roles, save people and update applicants
        talent:read: See your roles, AI search matches, the profiles they open and your chats
      tokenUrl: https://hirelabs.io/token
  name: oauth2
  notes:
  - 'The page says the request expired: it is good for one hour.'
  - A connection you do not use for 30 days asks you to sign in again.
  - Free accounts also start @hirelabsbot and join @hirelabs on Telegram.
  pkce: S256
  registration_endpoint: https://hirelabs.io/register
  revocation_endpoint: https://hirelabs.io/revoke
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: hirelabs-io-authentication
source_filename: hirelabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hirelabs.io/docs/mcp\ndocs: https://hirelabs.io/docs/mcp\nsummary: OAuth 2.0 authorization code flow with PKCE (S256) and dynamic client registration for the remote MCP server; no API keys. Users sign in with email or Telegram.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://hirelabs.io/authorize\n      tokenUrl: https://hirelabs.io/token\n      refreshUrl: https://hirelabs.io/token\n      scopes:\n        talent:read: See your roles, AI search matches, the profiles they open and your chats\n        match:run: Run AI searches for your roles (they use your plan's searches)\n        roles:write: Add roles, save people and update applicants\n        chat:write: Start chats and send messages for you\n  registration_endpoint: https://hirelabs.io/register\n  revocation_endpoint: https://hirelabs.io/revoke\n  pkce: S256\n  token_endpoint_auth_methods:\n  - client_secret_post\n\
  \  - client_secret_basic\n  bearer_methods:\n  - header\n  evidence:\n  - https://hirelabs.io/.well-known/oauth-authorization-server\n  - https://hirelabs.io/.well-known/oauth-protected-resource/mcp\n  notes:\n  - 'The page says the request expired: it is good for one hour.'\n  - A connection you do not use for 30 days asks you to sign in again.\n  - Free accounts also start @hirelabsbot and join @hirelabs on Telegram.\napi_keys: false\n"
source_yaml_url: https://artifacts.apis.io/hirelabs-io/authentication/hirelabs-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Recruiting
- Hiring
- iGaming
- Web3
- Talent Search
- Artificial Intelligence
- MCP
---
