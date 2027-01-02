---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SkimGuard Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkimGuard declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: SkimGuard
provider_slug: skimguard-io
scheme_count: 4
schemes:
- description: Public tier -- seven read-only tools, no key, no account ("No key for the public tier").
  name: none
  type: none
- description: Paid tier key created in the business or partner portal; "A key is shown once when it's created and only a hash is stored". Cancelling a subscription turns off every key it created.
  header: X-MCP-Key
  in: header
  name: X-MCP-Key
  type: apiKey
- authorizationUrl: https://auth.skimguard.io/authorize
  authorization_server_metadata: https://auth.skimguard.io/.well-known/oauth-authorization-server
  code_challenge_methods:
  - S256
  description: '"SkimGuard supports OAuth 2.1" for hosted assistants. Authorization code with PKCE (S256), dynamic client registration.'
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://auth.skimguard.io
  name: oauth2
  protected_resource_metadata: https://mcp.skimguard.io/.well-known/oauth-protected-resource
  scopes:
  - skimguard:business
  - skimguard:partner
  - skimguard:licensee
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
- description: '"The server also accepts a Firebase ID token as Authorization: Bearer <token> when you call from a signed-in SkimGuard portal session."'
  name: firebase-bearer
  scheme: bearer
  type: http
slug: skimguard-io-authentication
source_filename: skimguard-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skimguard.io/mcp/\ndocs: https://skimguard.io/mcp/\nnote: SkimGuard publishes no OpenAPI; this profile is read from the MCP docs page and the OAuth discovery documents (GET only). The public tier needs no credentials.\nschemes:\n- name: none\n  type: none\n  description: Public tier -- seven read-only tools, no key, no account (\"No key for the public tier\").\n- name: X-MCP-Key\n  type: apiKey\n  in: header\n  header: X-MCP-Key\n  description: Paid tier key created in the business or partner portal; \"A key is shown once when it's created and only a hash is stored\". Cancelling a subscription turns off every key it created.\n- name: oauth2\n  type: oauth2\n  description: '\"SkimGuard supports OAuth 2.1\" for hosted assistants. Authorization code with PKCE (S256), dynamic client registration.'\n  protected_resource_metadata: https://mcp.skimguard.io/.well-known/oauth-protected-resource\n  authorization_server_metadata:\
  \ https://auth.skimguard.io/.well-known/oauth-authorization-server\n  issuer: https://auth.skimguard.io\n  authorizationUrl: https://auth.skimguard.io/authorize\n  grant_types: [authorization_code, refresh_token]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [none, client_secret_post]\n  dynamic_client_registration: true\n  scopes: [skimguard:business, skimguard:partner, skimguard:licensee]\n- name: firebase-bearer\n  type: http\n  scheme: bearer\n  description: '\"The server also accepts a Firebase ID token as Authorization: Bearer <token> when you call from a signed-in SkimGuard portal session.\"'\nerrors:\n- status: 401\n  meaning: anonymous caller invoking a tool above the public tier\n- status: 403\n  meaning: insufficient_scope -- tier too low for the tool\n"
source_yaml_url: https://artifacts.apis.io/skimguard-io/authentication/skimguard-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Payment Security
- Fraud Prevention
- Card Skimming
- Retail
- PCI DSS
- MCP
- Mobile App
---
