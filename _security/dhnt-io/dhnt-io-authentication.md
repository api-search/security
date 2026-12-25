---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: DHNT Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: DHNT Inc. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DHNT Inc.
provider_slug: dhnt-io
scheme_count: 1
schemes:
- applies_to: https://ai.dhnt.io/mcp
  authorization_endpoint: https://ai.dhnt.io/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: true
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://ai.dhnt.io
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://ai.dhnt.io/.well-known/oauth-protected-resource
  registration_endpoint: https://ai.dhnt.io/register
  revocation_endpoint: https://ai.dhnt.io/revoke
  scopes:
  - mcp:read
  - mcp:write
  - offline_access
  token_endpoint: https://ai.dhnt.io/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
  version: '2.1'
slug: dhnt-io-authentication
source_filename: dhnt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://ai.dhnt.io/.well-known/oauth-authorization-server\ndocs: https://ai.dhnt.io/connect.md\nname: DHNT authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  version: '2.1'\n  applies_to: https://ai.dhnt.io/mcp\n  flows: [authorization_code]\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  issuer: https://ai.dhnt.io\n  authorization_endpoint: https://ai.dhnt.io/authorize\n  token_endpoint: https://ai.dhnt.io/token\n  revocation_endpoint: https://ai.dhnt.io/revoke\n  registration_endpoint: https://ai.dhnt.io/register\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  bearer_methods: [header]\n  scopes: [mcp:read, mcp:write, offline_access]\n  protected_resource_metadata: https://ai.dhnt.io/.well-known/oauth-protected-resource\nnote: Read from the published RFC 8414 / RFC 9728 metadata\
  \ documents (GET only); no auth endpoint was called. Anonymous requests to https://ai.dhnt.io/mcp return 401 (preflight). The server card also states type \"cookie-or-oauth2\".\n"
source_yaml_url: https://artifacts.apis.io/dhnt-io/authentication/dhnt-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- MCP
- Self-Hosting
- Developer Tools
- Mesh Networking
- Agent Skills
---
