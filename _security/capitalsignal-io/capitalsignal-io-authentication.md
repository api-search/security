---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Capital Signal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Capital Signal declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Capital Signal
provider_slug: capitalsignal-io
scheme_count: 2
schemes:
- authorization_endpoint: https://capitalsignal.io/authorize
  authorization_server_metadata: https://capitalsignal.io/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  default: true
  discovery: https://capitalsignal.io/.well-known/oauth-protected-resource
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://capitalsignal.io
  name: oauth
  pkce: S256
  registration_endpoint: https://capitalsignal.io/api/oauth/register
  scopes:
  - mcp
  - offline_access
  token_endpoint: https://capitalsignal.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
  verified: probed (GET of the two published well-known discovery documents only; no auth endpoint was called)
- env_var: CAPSIG_KEY
  header: 'Authorization: Bearer cs_live_…'
  issuance: Sign in at https://capitalsignal.io, open settings → New key. The key is shown once.
  key_prefix: cs_live_
  name: api-key
  revocation: If you leak a key in a repo or chat, revoke it and make a new one in Settings.
  scheme: bearer
  type: http
slug: capitalsignal-io-authentication
source_filename: capitalsignal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\ndocs: https://capitalsignal.io/docs\nsource:\n- https://capitalsignal.io/llms.txt\n- https://capitalsignal.io/docs\n- https://capitalsignal.io/.well-known/oauth-protected-resource\n- https://capitalsignal.io/.well-known/oauth-authorization-server\nsummary: The remote MCP server at https://capitalsignal.io/api/mcp accepts OAuth (the default, discovered via RFC 9728 protected-resource metadata) or an API key sent as a bearer token. The local stdio server (npm capsig-mcp) reads the key from the CAPSIG_KEY environment variable.\nschemes:\n- name: oauth\n  type: oauth2\n  default: true\n  discovery: https://capitalsignal.io/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://capitalsignal.io/.well-known/oauth-authorization-server\n  issuer: https://capitalsignal.io\n  authorization_endpoint: https://capitalsignal.io/authorize\n  token_endpoint: https://capitalsignal.io/api/oauth/token\n  registration_endpoint:\
  \ https://capitalsignal.io/api/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  client_id_metadata_document_supported: true\n  scopes: [mcp, offline_access]\n  bearer_methods: [header]\n  verified: probed (GET of the two published well-known discovery documents only; no auth endpoint was called)\n- name: api-key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer cs_live_…'\n  key_prefix: cs_live_\n  issuance: Sign in at https://capitalsignal.io, open settings → New key. The key is shown once.\n  revocation: If you leak a key in a repo or chat, revoke it and make a new one in Settings.\n  env_var: CAPSIG_KEY\n"
source_yaml_url: https://artifacts.apis.io/capitalsignal-io/authentication/capitalsignal-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Financial Data
- ASX
- Stock Market
- Company Announcements
- Investment Research
- MCP
- Australia
---
