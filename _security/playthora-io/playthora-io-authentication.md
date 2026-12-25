---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Playthora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Playthora declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Playthora
provider_slug: playthora-io
scheme_count: 2
schemes:
- applies_to:
  - Publish API (POST https://playthora.io/api/publish)
  - playthora-publish.js
  - mcp-bridge.js
  - MCP server with a static header
  description: 'Personal API token created in Studio → API tokens ("Copy it right away, it is only shown once."). "Send it with every request as Authorization: Bearer pt_YOUR_TOKEN." Tokens are prefixed pt_. "Anyone with it can change your games."'
  env_var: PLAYTHORA_TOKEN
  name: apiToken
  scheme: bearer
  token_prefix: pt_
  type: http
- applies_to:
  - Remote MCP server https://playthora.io/mcp
  client_id_metadata_document_supported: true
  description: MCP clients sign in through a Playthora page and press Allow; connections can be revoked in Studio → Connected apps. Discovery read from the provider's well-known documents.
  discovery:
    authorization_server: https://playthora.io/.well-known/oauth-authorization-server
    protected_resource: https://playthora.io/.well-known/oauth-protected-resource
  dynamic_client_registration: https://playthora.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://playthora.io/oauth/authorize
      refreshUrl: https://playthora.io/oauth/token
      scopes:
        games: Manage the signed-in creator's games
      tokenUrl: https://playthora.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  revocation_endpoint: https://playthora.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: playthora-io-authentication
source_filename: playthora-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Playthora authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://playthora.io/developers\ndocs: https://playthora.io/developers#mcp\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  applies_to: [Publish API (POST https://playthora.io/api/publish), playthora-publish.js, mcp-bridge.js, MCP server with a static header]\n  description: 'Personal API token created in Studio → API tokens (\"Copy it right away, it is only shown once.\"). \"Send it with every request as Authorization: Bearer pt_YOUR_TOKEN.\" Tokens are prefixed pt_. \"Anyone with it can change your games.\"'\n  token_prefix: pt_\n  env_var: PLAYTHORA_TOKEN\n- name: oauth2\n  type: oauth2\n  applies_to: [Remote MCP server https://playthora.io/mcp]\n  description: MCP clients sign in through a Playthora page and press Allow; connections can be revoked in Studio → Connected apps. Discovery read from the provider's well-known documents.\n  discovery:\n    protected_resource: https://playthora.io/.well-known/oauth-protected-resource\n\
  \    authorization_server: https://playthora.io/.well-known/oauth-authorization-server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://playthora.io/oauth/authorize\n      tokenUrl: https://playthora.io/oauth/token\n      refreshUrl: https://playthora.io/oauth/token\n      scopes:\n        games: Manage the signed-in creator's games\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  dynamic_client_registration: https://playthora.io/oauth/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [none]\n  revocation_endpoint: https://playthora.io/oauth/revoke\nnote: OAuth endpoints are recorded from the published discovery documents only; none of them were called.\n"
source_yaml_url: https://artifacts.apis.io/playthora-io/authentication/playthora-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Games
- Browser Games
- Generative AI
- Game Hosting
- Game SDK
- MCP
---
