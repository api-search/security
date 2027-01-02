---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: mobileappdesign Authentication
name_suffix: Authentication
oauth_flows: []
overview: mobileappdesign declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: mobileappdesign
provider_slug: mobileappdesign-io
scheme_count: 2
schemes:
- description: 'Replace YOUR_API_KEY with the key from your account page. Used by Claude Code, Cursor and Codex: --header "Authorization: Bearer YOUR_API_KEY".'
  header: Authorization
  in: header
  name: apiKeyBearer
  scheme: bearer
  type: http
- client_id_metadata_document_supported: true
  description: Claude.ai and ChatGPT add the server as a custom connector and sign the user in with their mobileappdesign account.
  flows:
    authorizationCode:
      authorizationUrl: https://clerk.mobileappdesign.io/oauth/authorize
      refreshUrl: https://clerk.mobileappdesign.io/oauth/token
      tokenUrl: https://clerk.mobileappdesign.io/oauth/token
    deviceCode:
      deviceAuthorizationUrl: https://clerk.mobileappdesign.io/oauth/device_authorization
      tokenUrl: https://clerk.mobileappdesign.io/oauth/token
  issuer: https://clerk.mobileappdesign.io
  jwks_uri: https://clerk.mobileappdesign.io/.well-known/jwks.json
  name: oauth2
  pkce: S256
  revocation_endpoint: https://clerk.mobileappdesign.io/oauth/token/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: mobileappdesign-io-authentication
source_filename: mobileappdesign-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.mobileappdesign.io/mcp\n- https://www.mobileappdesign.io/.well-known/oauth-protected-resource/api/mcp\n- https://www.mobileappdesign.io/.well-known/oauth-authorization-server\ndocs: https://www.mobileappdesign.io/mcp\nsummary: The only programmatic surface is the remote MCP server at https://www.mobileappdesign.io/api/mcp. It accepts a Bearer API key (created on the account page, up to five per account, revocable) or an OAuth 2.0 access token from the Clerk-hosted authorization server clerk.mobileappdesign.io (authorization code with PKCE S256, refresh token, device code). A Pro subscription is required either way; tools fail with \"pro_required\" otherwise.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'Replace YOUR_API_KEY with the key from your account page. Used by Claude Code, Cursor and Codex: --header \"Authorization: Bearer YOUR_API_KEY\"\
  .'\n- name: oauth2\n  type: oauth2\n  description: Claude.ai and ChatGPT add the server as a custom connector and sign the user in with their mobileappdesign account.\n  issuer: https://clerk.mobileappdesign.io\n  flows:\n    authorizationCode:\n      authorizationUrl: https://clerk.mobileappdesign.io/oauth/authorize\n      tokenUrl: https://clerk.mobileappdesign.io/oauth/token\n      refreshUrl: https://clerk.mobileappdesign.io/oauth/token\n    deviceCode:\n      deviceAuthorizationUrl: https://clerk.mobileappdesign.io/oauth/device_authorization\n      tokenUrl: https://clerk.mobileappdesign.io/oauth/token\n  pkce: S256\n  revocation_endpoint: https://clerk.mobileappdesign.io/oauth/token/revoke\n  jwks_uri: https://clerk.mobileappdesign.io/.well-known/jwks.json\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic, none, client_secret_post]\n"
source_yaml_url: https://artifacts.apis.io/mobileappdesign-io/authentication/mobileappdesign-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Design
- Mobile App
- iOS
- UI Patterns
- MCP
- Design Inspiration
---
