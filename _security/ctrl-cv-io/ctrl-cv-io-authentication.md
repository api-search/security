---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ctrl-cv Authentication
name_suffix: Authentication
oauth_flows: []
overview: ctrl-cv declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ctrl-cv
provider_slug: ctrl-cv-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  docs_quote: When the app asks you to sign in, continue with Google. Use the same Google account in every app, because each account has its own clipboard.
  flows:
    authorizationCode:
      authorizationUrl: https://app.ctrl-cv.io/authorize
      refreshUrl: https://app.ctrl-cv.io/token
      scopes:
        https://www.googleapis.com/auth/userinfo.email: Google account email address
        openid: OpenID Connect sign-in
      tokenUrl: https://app.ctrl-cv.io/token
  identity_provider: Google
  name: oauth2
  pkce: S256
  registration_endpoint: https://app.ctrl-cv.io/register
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  type: oauth2
slug: ctrl-cv-io-authentication
source_filename: ctrl-cv-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://ctrl-cv.io/docs/\n- https://app.ctrl-cv.io/.well-known/oauth-authorization-server\n- https://app.ctrl-cv.io/.well-known/oauth-protected-resource/mcp\ndocs: https://ctrl-cv.io/docs/\nsummary: The remote MCP server at https://app.ctrl-cv.io/mcp is protected by OAuth 2.0 (authorization code + PKCE S256) with the user signing in through Google; clients discover the authorization server from RFC 9728 protected-resource metadata advertised in the 401 WWW-Authenticate header, and can register dynamically or use a client ID metadata document. There are no API keys.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.ctrl-cv.io/authorize\n      tokenUrl: https://app.ctrl-cv.io/token\n      refreshUrl: https://app.ctrl-cv.io/token\n      scopes:\n        openid: OpenID Connect sign-in\n        https://www.googleapis.com/auth/userinfo.email: Google account email address\n\
  \  pkce: S256\n  registration_endpoint: https://app.ctrl-cv.io/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [none, private_key_jwt]\n  bearer_methods: [header]\n  identity_provider: Google\n  docs_quote: When the app asks you to sign in, continue with Google. Use the same Google account in every app, because each account has its own clipboard.\n"
source_yaml_url: https://artifacts.apis.io/ctrl-cv-io/authentication/ctrl-cv-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Clipboard
- AI Assistant
- Productivity
- Context Sharing
- OAuth
---
