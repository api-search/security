---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RDash Authentication
name_suffix: Authentication
oauth_flows: []
overview: RDash declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RDash
provider_slug: rdash
scheme_count: 1
schemes:
- authorization_servers:
  - client_id_metadata_document_supported: true
    issuer: https://rdash.ai
    metadata: https://rdash.ai/.well-known/oauth-authorization-server
    scopes:
    - mcp
  - dynamic_client_registration: true
    issuer: https://api.rdash.io
    metadata: https://api.rdash.io/.well-known/oauth-authorization-server
    scopes:
    - mcp:read
    - mcp:tool:ask_rdash
    - mcp:tool:search_entities
    - mcp:tool:search_help
  client_authentication: none (public clients)
  flows:
  - authorization_code
  - refresh_token
  pkce: S256
  revocation: Revoked tokens stop working immediately (RFC 7009 revocation endpoint advertised).
  surface: RDash AI integration (MCP) for ChatGPT / Claude
  token_lifetimes:
    access_token: 1 hour
    refresh_token: 30 days, or earlier if you disconnect or access is revoked
  type: oauth2
slug: rdash-authentication
source_filename: rdash-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://rdash.ai/privacy-policy/\n- https://rdash.ai/.well-known/oauth-authorization-server\n- https://api.rdash.io/.well-known/oauth-authorization-server\ndocs: https://rdash.ai/privacy-policy/\nschemes:\n- type: oauth2\n  surface: RDash AI integration (MCP) for ChatGPT / Claude\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  client_authentication: none (public clients)\n  authorization_servers:\n  - issuer: https://rdash.ai\n    metadata: https://rdash.ai/.well-known/oauth-authorization-server\n    client_id_metadata_document_supported: true\n    scopes: [mcp]\n  - issuer: https://api.rdash.io\n    metadata: https://api.rdash.io/.well-known/oauth-authorization-server\n    dynamic_client_registration: true\n    scopes: ['mcp:read', 'mcp:tool:ask_rdash', 'mcp:tool:search_entities', 'mcp:tool:search_help']\n  token_lifetimes:\n    access_token: 1 hour\n    refresh_token: 30 days, or earlier if you disconnect\
  \ or access is revoked\n  revocation: Revoked tokens stop working immediately (RFC 7009 revocation endpoint advertised).\nsummary: >-\n  RDash publishes no public REST API. Its documented machine surface is the read-only AI\n  integration (MCP) authenticated with user OAuth tokens issued through PKCE authorization-code\n  flows advertised in RFC 8414 metadata on rdash.ai and api.rdash.io.\n"
source_yaml_url: https://artifacts.apis.io/rdash/authentication/rdash-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Construction
- Construction Management
- Project Management
- Procurement
- Software-as-a-Service
- B2B
- MCP
---
