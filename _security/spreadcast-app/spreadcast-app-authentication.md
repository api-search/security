---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- http
description: Spreadcast authenticates MCP clients to its remote server at https://spreadcast.app/api/mcp either with OAuth 2.1 (Sign in with Spreadcast, used by Claude and ChatGPT) or with a user-minted API key sent as a Bearer header (used by Claude Code, Cursor and other editor tools). Both schemes are read from the provider's own OAuth 2.0 Authorization Server Metadata and Protected Resource documents at the listed well-known URLs on 2026-12-24.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Spreadcast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spreadcast secures its APIs with oauth2 and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Spreadcast
provider_slug: spreadcast-app
scheme_count: 2
schemes:
- authorization_response_iss_parameter_supported: true
  consent:
    choices:
    - Make Drafts
    - Make and Publish
    default: Make Drafts
    notes: The consent screen shows the two choices to the signed-in user; new connections default to "Make Drafts" and the connection has to be made again to switch to "Make and Publish" (docs/connect-ai-assistant).
  description: OAuth 2.1 Authorization Code flow with PKCE, used by Claude, ChatGPT and any MCP client that follows the MCP authorization specification. The /tools/social-media-mcp-server page says tokens are bound to the Spreadcast MCP resource and that "a token issued for Spreadcast cannot be replayed somewhere else", that access tokens last one hour, and that refresh tokens last sixty days and rotate on use.
  dynamic_client_registration:
    client_id_metadata_document_supported: true
    registration_endpoint: https://spreadcast.app/api/oauth/register
    supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://spreadcast.app/oauth/authorize
      refreshUrl: https://spreadcast.app/api/oauth/token
      scopes:
        offline_access: Issue a refresh token so the assistant can act after the user leaves the page.
        posts:publish: Schedule and publish posts to the connected social networks.
        posts:write: Design posts and carousels and save them as drafts in the signed-in account.
      tokenUrl: https://spreadcast.app/api/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  name: Sign in with Spreadcast (OAuth 2.1)
  pkce:
    code_challenge_methods_supported:
    - S256
    required: true
  response_types_supported:
  - code
  revocation_endpoint: https://spreadcast.app/api/oauth/revoke
  token_endpoint_auth_methods_supported:
  - none
  - client_secret_post
  - client_secret_basic
  - private_key_jwt
  token_lifetimes:
    access_token: 1 hour
    refresh_token: 60 days, rotated on every use
    source: https://spreadcast.app/tools/social-media-mcp-server
  type: oauth2
- description: A user-minted key sent as Authorization. Bearer <key> on every request. Keys are made in Settings, AI Assistants, "Use a Key", with a per-key Can Publish Posts toggle that gates posts:publish. Each account may hold up to 10 keys (docs/api-keys). Keys are shown only once at creation.
  docs: https://spreadcast.app/docs/api-keys
  header: 'Authorization: Bearer <key>'
  key_location: header
  limits:
    max_keys_per_account: 10
  name: API Key (Bearer)
  publish_toggle: Can Publish Posts (per-key, chosen when the key is made)
  scheme: bearer
  type: http
slug: spreadcast-app-authentication
source_filename: spreadcast-app-authentication.yml
source_heading: Authentication Profile
source_url: https://spreadcast.app/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://spreadcast.app/.well-known/oauth-authorization-server\nsources:\n- https://spreadcast.app/.well-known/oauth-authorization-server\n- https://spreadcast.app/.well-known/oauth-protected-resource\n- https://spreadcast.app/docs/connect-ai-assistant\n- https://spreadcast.app/docs/api-keys\n- https://spreadcast.app/tools/social-media-mcp-server\ndocs: https://spreadcast.app/docs/connect-ai-assistant\ndescription: >-\n  Spreadcast authenticates MCP clients to its remote server at\n  https://spreadcast.app/api/mcp either with OAuth 2.1 (Sign in with\n  Spreadcast, used by Claude and ChatGPT) or with a user-minted API key\n  sent as a Bearer header (used by Claude Code, Cursor and other editor\n  tools). Both schemes are read from the provider's own OAuth 2.0\n  Authorization Server Metadata and Protected Resource documents at the\n  listed well-known URLs on 2026-12-24.\nsummary:\n  types:\n  - oauth2\n  - http\n  resource_server:\
  \ https://spreadcast.app/api/mcp\n  authorization_server: https://spreadcast.app\n  pkce_required: true\n  dynamic_client_registration: true\nschemes:\n- name: Sign in with Spreadcast (OAuth 2.1)\n  type: oauth2\n  description: >-\n    OAuth 2.1 Authorization Code flow with PKCE, used by Claude, ChatGPT\n    and any MCP client that follows the MCP authorization specification.\n    The /tools/social-media-mcp-server page says tokens are bound to the\n    Spreadcast MCP resource and that \"a token issued for Spreadcast\n    cannot be replayed somewhere else\", that access tokens last one\n    hour, and that refresh tokens last sixty days and rotate on use.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://spreadcast.app/oauth/authorize\n      tokenUrl: https://spreadcast.app/api/oauth/token\n      refreshUrl: https://spreadcast.app/api/oauth/token\n      scopes:\n        'posts:write': Design posts and carousels and save them as drafts in the signed-in account.\n       \
  \ 'posts:publish': Schedule and publish posts to the connected social networks.\n        offline_access: Issue a refresh token so the assistant can act after the user leaves the page.\n  pkce:\n    required: true\n    code_challenge_methods_supported:\n    - S256\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  response_types_supported:\n  - code\n  token_endpoint_auth_methods_supported:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  - private_key_jwt\n  dynamic_client_registration:\n    supported: true\n    registration_endpoint: https://spreadcast.app/api/oauth/register\n    client_id_metadata_document_supported: true\n  revocation_endpoint: https://spreadcast.app/api/oauth/revoke\n  authorization_response_iss_parameter_supported: true\n  consent:\n    choices:\n    - Make Drafts\n    - Make and Publish\n    default: Make Drafts\n    notes: >-\n      The consent screen shows the two choices to the signed-in user;\n      new connections default to\
  \ \"Make Drafts\" and the connection has to\n      be made again to switch to \"Make and Publish\" (docs/connect-ai-assistant).\n  token_lifetimes:\n    access_token: 1 hour\n    refresh_token: 60 days, rotated on every use\n    source: https://spreadcast.app/tools/social-media-mcp-server\n- name: API Key (Bearer)\n  type: http\n  scheme: bearer\n  description: >-\n    A user-minted key sent as Authorization. Bearer <key> on every\n    request. Keys are made in Settings, AI Assistants, \"Use a Key\",\n    with a per-key Can Publish Posts toggle that gates posts:publish.\n    Each account may hold up to 10 keys (docs/api-keys). Keys are shown\n    only once at creation.\n  header: 'Authorization: Bearer <key>'\n  key_location: header\n  publish_toggle: Can Publish Posts (per-key, chosen when the key is made)\n  limits:\n    max_keys_per_account: 10\n  docs: https://spreadcast.app/docs/api-keys\nnotes:\n  mcp_endpoint: https://spreadcast.app/api/mcp\n  mcp_transport: streamable HTTP\n  mcp_probe:\
  \ >-\n    An anonymous JSON-RPC to https://spreadcast.app/api/mcp returns\n    HTTP 401 with WWW-Authenticate pointing at the protected-resource\n    document (preflight 2026-12-24).\n"
source_yaml_url: https://artifacts.apis.io/spreadcast-app/authentication/spreadcast-app-authentication.yml
summary_line: oauth2/http · 2 schemes
tags:
- Social Media
- Scheduling
- Content Creation
- Marketing
- Automation
- MCP
- App Marketing
---
