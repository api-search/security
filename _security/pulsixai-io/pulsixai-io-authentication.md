---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pulsix Intelligence Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pulsix Intelligence declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Pulsix Intelligence
provider_slug: pulsixai-io
scheme_count: 3
schemes:
- description: Free tools work without an account at 10 calls a minute and 100 a day from one network address. Priced tools return previews.
  name: anonymous
  type: none
- description: Create a key on the account page; one is also shown, once, the first time you pay for a result. An account can hold 5 keys; keys are stored only as hashes and a lost key cannot be shown again. One button replaces every key at once. Signing in with an API key shows possession of the key, not who the person is, so it cannot manage a team.
  docs: https://pulsixintelligence.ai/docs/teams
  format: Bearer <key>
  header: Authorization
  in: header
  name: apiKey
  scheme: bearer
  type: http
- authorization_server_metadata: https://mcp.pulsixai.io/.well-known/oauth-authorization-server
  description: Connect to https://mcp.pulsixai.io/mcp?auth=oauth. It answers 401 with the resource-metadata pointer the MCP authorization specification describes. Tokens are opaque and stored only as hashes; an expired or revoked token gets the same 401, so a client refreshes. Values above (issuer, grants, PKCE method, scope) were read by GET from the two published well-known documents on 2026-12-25 (both HTTP 200).
  dynamic_client_registration: true
  flows:
    authorizationCode:
      pkce: S256
      scopes:
        pulsix: Access to the Pulsix Intelligence MCP server
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://mcp.pulsixai.io
  name: oauth2
  protected_resource_metadata: https://mcp.pulsixai.io/.well-known/oauth-protected-resource/mcp
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
  version: OAuth 2.1
slug: pulsixai-io-authentication
source_filename: pulsixai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pulsixintelligence.ai/docs/mcp\ndocs: https://pulsixintelligence.ai/docs/mcp\nsummary: 'The Pulsix Intelligence MCP server (https://mcp.pulsixai.io/mcp) offers three ways to be identified: no account (free tools at 10 calls a minute and 100 a day from one network address; priced\n  tools return previews), an API key sent as \"Authorization: Bearer <key>\", or OAuth sign-in at https://mcp.pulsixai.io/mcp?auth=oauth (OAuth 2.1 with PKCE and dynamic client registration). \"Access is never\n  forced: /mcp without ?auth=oauth still answers callers with no account and callers with a key.\" Keys and tokens are stored only as hashes.'\nschemes:\n- name: anonymous\n  type: none\n  description: Free tools work without an account at 10 calls a minute and 100 a day from one network address. Priced tools return previews.\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <key>\n\
  \  description: Create a key on the account page; one is also shown, once, the first time you pay for a result. An account can hold 5 keys; keys are stored only as hashes and a lost key cannot be shown again.\n    One button replaces every key at once. Signing in with an API key shows possession of the key, not who the person is, so it cannot manage a team.\n  docs: https://pulsixintelligence.ai/docs/teams\n- name: oauth2\n  type: oauth2\n  version: OAuth 2.1\n  flows:\n    authorizationCode:\n      pkce: S256\n      scopes:\n        pulsix: Access to the Pulsix Intelligence MCP server\n  dynamic_client_registration: true\n  issuer: https://mcp.pulsixai.io\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods_supported:\n  - client_secret_post\n  - client_secret_basic\n  - none\n  protected_resource_metadata: https://mcp.pulsixai.io/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: https://mcp.pulsixai.io/.well-known/oauth-authorization-server\n\
  \  description: Connect to https://mcp.pulsixai.io/mcp?auth=oauth. It answers 401 with the resource-metadata pointer the MCP authorization specification describes. Tokens are opaque and stored only as hashes;\n    an expired or revoked token gets the same 401, so a client refreshes. Values above (issuer, grants, PKCE method, scope) were read by GET from the two published well-known documents on 2026-12-25 (both\n    HTTP 200).\ndocs_also:\n- https://pulsixintelligence.ai/docs/teams\n- https://pulsixintelligence.ai/connect\n"
source_yaml_url: https://artifacts.apis.io/pulsixai-io/authentication/pulsixai-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Property Data
- Real Estate
- Commercial Buildings
- Energy
- MCP
- Artificial Intelligence
- Building Intelligence
---
