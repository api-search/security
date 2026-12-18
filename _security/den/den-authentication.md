---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Den Authentication
name_suffix: Authentication
oauth_flows: []
overview: Den declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Den
provider_slug: den
scheme_count: 1
schemes:
- applies_to:
  - https://den.talk/mcp
  - https://den.talk/a2a
  client_id_metadata_document_supported: true
  description: OAuth 2.1 authorization code with PKCE; the user signs in with their phone number and receives a texted code.
  dynamic_client_registration: https://den.talk/register
  flows:
    authorizationCode:
      authorizationUrl: https://den.talk/authorize
      refreshUrl: https://den.talk/token
      scopes: {}
      tokenUrl: https://den.talk/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  name: den
  pkce:
    code_challenge_methods_supported:
    - S256
  protected_resource_metadata: https://den.talk/.well-known/oauth-protected-resource
  revocation_endpoint: https://den.talk/revoke
  scopes_supported: []
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: den-authentication
source_filename: den-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource:\n- https://github.com/get-den/den\n- https://den.talk/.well-known/oauth-authorization-server\n- https://den.talk/.well-known/oauth-protected-resource\n- https://den.talk/.well-known/agent-card.json\n- https://den.talk/support\ndocs: https://github.com/get-den/den\nnote: Den publishes no OpenAPI; this profile is read from the README (\"OAuth 2.1 with PKCE, sign in with your phone number\"), the support page, and the OAuth discovery documents and A2A agent card fetched with GET. No auth endpoint was called.\nschemes:\n- name: den\n  type: oauth2\n  applies_to:\n  - https://den.talk/mcp\n  - https://den.talk/a2a\n  description: OAuth 2.1 authorization code with PKCE; the user signs in with their phone number and receives a texted code.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://den.talk/authorize\n      tokenUrl: https://den.talk/token\n      refreshUrl: https://den.talk/token\n      scopes: {}\n  pkce:\n\
  \    code_challenge_methods_supported:\n    - S256\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods_supported:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  revocation_endpoint: https://den.talk/revoke\n  dynamic_client_registration: https://den.talk/register\n  client_id_metadata_document_supported: true\n  protected_resource_metadata: https://den.talk/.well-known/oauth-protected-resource\n  scopes_supported: []\n"
source_yaml_url: https://artifacts.apis.io/den/authentication/den-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social Network
- Artificial Intelligence
- AI Agents
- MCP
- Consumer
- Messaging
- Y Combinator
---
