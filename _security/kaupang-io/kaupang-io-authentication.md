---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kaupang Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kaupang declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Kaupang
provider_slug: kaupang-io
scheme_count: 2
schemes:
- applies_to: https://kaupang.io/mcp
  description: 'Per llms.txt: "Sign-in: OAuth 2.1 with dynamic client registration and PKCE. The user signs in with a Bluesky account."'
  dynamic_client_registration: true
  flows:
    authorizationCode:
      pkce: S256
  grant_types_supported:
  - authorization_code
  - refresh_token
  identity_provider: Bluesky (AT Protocol account)
  issuer: https://kaupang.io/
  metadata_url: https://kaupang.io/.well-known/oauth-authorization-server
  name: kaupang_oauth
  response_types_supported:
  - code
  revocation: true
  scopes:
  - varde
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - none
  type: oauth2
- applies_to:
  - https://kaupang.io/open
  - https://kaupang.io/beacons.json
  description: No sign-in for the open surface. llms.txt says "Looking is all that is open."
  name: none
  type: none
slug: kaupang-io-authentication
source_filename: kaupang-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://kaupang.io/llms.txt\n- https://kaupang.io/.well-known/oauth-authorization-server\ndocs: https://kaupang.io/llms.txt\nsummary: The full MCP server (https://kaupang.io/mcp) needs OAuth 2.1 sign-in (authorization code with PKCE, dynamic client registration), and the user signs in with a Bluesky account. The read-only surfaces (https://kaupang.io/open MCP server, https://kaupang.io/beacons.json) need no sign-in.\nschemes:\n- name: kaupang_oauth\n  type: oauth2\n  description: 'Per llms.txt: \"Sign-in: OAuth 2.1 with dynamic client registration and PKCE. The user signs in with a Bluesky account.\"'\n  applies_to: https://kaupang.io/mcp\n  metadata_url: https://kaupang.io/.well-known/oauth-authorization-server\n  issuer: https://kaupang.io/\n  flows:\n    authorizationCode:\n      pkce: S256\n  grant_types_supported: [authorization_code, refresh_token]\n  response_types_supported: [code]\n  token_endpoint_auth_methods_supported:\
  \ [client_secret_post, none]\n  dynamic_client_registration: true\n  revocation: true\n  scopes: [varde]\n  identity_provider: Bluesky (AT Protocol account)\n- name: none\n  type: none\n  description: No sign-in for the open surface. llms.txt says \"Looking is all that is open.\"\n  applies_to:\n  - https://kaupang.io/open\n  - https://kaupang.io/beacons.json\n"
source_yaml_url: https://artifacts.apis.io/kaupang-io/authentication/kaupang-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Marketplace
- MCP
- Negotiation
- Payments
- Escrow
- Agentic Commerce
---
