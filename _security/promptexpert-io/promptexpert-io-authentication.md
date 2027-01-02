---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Prompt Expert Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prompt Expert declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Prompt Expert
provider_slug: promptexpert-io
scheme_count: 1
schemes:
- applies_to: https://api.promptexpert.io/mcp
  authorizationUrl: https://api.promptexpert.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.promptexpert.io
  name: oauth2
  pkce:
  - S256
  registrationUrl: https://api.promptexpert.io/oauth/register
  revocationUrl: https://api.promptexpert.io/oauth/revoke
  scopes:
  - mcp
  - offline_access
  tokenUrl: https://api.promptexpert.io/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: promptexpert-io-authentication
source_filename: promptexpert-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.promptexpert.io/.well-known/oauth-authorization-server\ndocs: https://promptexpert.io/\nsummary: >-\n  The Prompt Expert MCP server (https://api.promptexpert.io/mcp) is protected by OAuth 2.0 authorization code\n  with PKCE (S256), advertised through RFC 9728 protected-resource metadata and RFC 8414 authorization-server\n  metadata on api.promptexpert.io. Dynamic client registration and client ID metadata documents are supported,\n  bearer tokens go in the Authorization header. Users sign in with Google or email (Supabase) in the consent step.\nschemes:\n  - name: oauth2\n    type: oauth2\n    flow: authorizationCode\n    issuer: https://api.promptexpert.io\n    authorizationUrl: https://api.promptexpert.io/oauth/authorize\n    tokenUrl: https://api.promptexpert.io/oauth/token\n    registrationUrl: https://api.promptexpert.io/oauth/register\n    revocationUrl: https://api.promptexpert.io/oauth/revoke\n    scopes:\
  \ [mcp, offline_access]\n    grant_types: [authorization_code, refresh_token]\n    pkce: [S256]\n    token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n    client_id_metadata_document_supported: true\n    bearer_methods: [header]\n    applies_to: https://api.promptexpert.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/promptexpert-io/authentication/promptexpert-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Prompt Engineering
- MCP
- Generative AI
- Productivity
- Browser Extension
---
