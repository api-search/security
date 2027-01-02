---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Oasis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oasis declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Oasis
provider_slug: oasisapp-io
scheme_count: 1
schemes:
- applies_to: https://dashboard.oasisapp.io/mcp
  authorization_server: https://dashboard.oasisapp.io
  bearer_methods:
  - header
  client_id_metadata_document: true
  description: Remote MCP server sign-in with the user's own Oasis login. "OAuth 2.1 + PKCE (`S256`), Dynamic Client Registration (RFC 7591), and Client ID Metadata Document (CIMD)".
  dynamic_client_registration: true
  name: oasis-mcp-oauth
  pkce: S256
  protected_resource_metadata: https://dashboard.oasisapp.io/.well-known/oauth-protected-resource
  token_scope_note: Access tokens are scoped strictly to the brands authorized for the signed-in Oasis user and can be revoked anytime in Oasis Settings.
  type: oauth2
  version: OAuth 2.1
slug: oasisapp-io-authentication
source_filename: oasisapp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Oasis authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/Highgagemedia/oasis-mcp\ndocs: https://oasisapp.io/ai\nschemes:\n- name: oasis-mcp-oauth\n  type: oauth2\n  version: OAuth 2.1\n  applies_to: https://dashboard.oasisapp.io/mcp\n  description: Remote MCP server sign-in with the user's own Oasis login. \"OAuth 2.1 + PKCE (`S256`), Dynamic Client Registration (RFC 7591), and Client ID Metadata Document (CIMD)\".\n  pkce: S256\n  dynamic_client_registration: true\n  client_id_metadata_document: true\n  authorization_server: https://dashboard.oasisapp.io\n  bearer_methods: [header]\n  protected_resource_metadata: https://dashboard.oasisapp.io/.well-known/oauth-protected-resource\n  token_scope_note: Access tokens are scoped strictly to the brands authorized for the signed-in Oasis user and can be revoked anytime in Oasis Settings.\nunauthenticated_status: 401\nnote: >-\n  The only documented programmatic surface is the remote MCP server.\
  \ No REST API keys are documented. An\n  /openapi.json served on oasisapp.io and dashboard.oasisapp.io describes an \"Internal Break-Glass & Operations API\"\n  (proof-of-work challenge, 2048-style \"grid consolidation\" to mint an X-Oasis-Break-Glass key, admin tenant/billing/\n  DB-snapshot endpoints). It is not linked from any docs page, reads as a honeypot/decoy, and is NOT recorded here as\n  a provider authentication scheme; none of its endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/oasisapp-io/authentication/oasisapp-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Commerce
- Analytics
- Shopify
- Marketing Attribution
- Advertising
- MCP
---
