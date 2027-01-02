---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: photoeditai.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: photoeditai.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: photoeditai.io
provider_slug: photoeditai-io
scheme_count: 2
schemes:
- applies_to: https://photoeditai.io/mcp
  authorizationUrl: https://photoeditai.io/api/auth/mcp/authorize
  client_id_metadata_document_supported: true
  flow: authorizationCode
  name: oauth2
  note: OAuth 2.1 sign-in with consent screen; token is issued for https://photoeditai.io/mcp only, renewed automatically and revocable from settings (docs).
  pkce: S256
  refreshUrl: https://photoeditai.io/api/auth/mcp/token
  registrationUrl: https://photoeditai.io/api/auth/mcp/register
  revocationUrl: https://photoeditai.io/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  tokenUrl: https://photoeditai.io/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- applies_to: https://photoeditai.io/mcp
  header: Authorization
  in: header
  name: apiKey
  note: 'Docs: ''For a script or a headless agent, leave out the browser step: create a key under Settings → API keys and send it as a bearer token. Keys come with every plan.'' A 403 with an API key means the key was revoked or belongs to another account.'
  scheme: bearer
  type: http
slug: photoeditai-io-authentication
source_filename: photoeditai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://photoeditai.io/mcp-server\n- https://photoeditai.io/.well-known/oauth-authorization-server\n- https://photoeditai.io/.well-known/oauth-protected-resource\ndocs: https://photoeditai.io/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://photoeditai.io/api/auth/mcp/authorize\n  tokenUrl: https://photoeditai.io/api/auth/mcp/token\n  refreshUrl: https://photoeditai.io/api/auth/mcp/token\n  revocationUrl: https://photoeditai.io/api/auth/mcp/revoke\n  registrationUrl: https://photoeditai.io/api/auth/mcp/register\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  applies_to: https://photoeditai.io/mcp\n  note: OAuth 2.1 sign-in with consent screen; token is issued for https://photoeditai.io/mcp only,\
  \ renewed automatically and revocable from settings (docs).\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: https://photoeditai.io/mcp\n  note: 'Docs: ''For a script or a headless agent, leave out the browser step: create a key under Settings → API keys and send it as a bearer token. Keys come with every plan.'' A 403 with an API key means\n    the key was revoked or belongs to another account.'\nsummary:\n  primary: oauth2 (authorization code + PKCE) for interactive MCP clients\n  headless: API key as bearer token\n  non_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/photoeditai-io/authentication/photoeditai-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Editing
- Generative AI
- MCP
---
