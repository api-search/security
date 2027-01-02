---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Sidetrip Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sidetrip declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sidetrip
provider_slug: sidetrip-ai
scheme_count: 2
schemes:
- description: 'Demo connectors are keyless: tools/list and tool calls need no credential (probed 2026-12-24).'
  name: none
  type: none
- client_id_metadata_document_supported: true
  description: Advertised in well-known metadata on each demo host (shown for demo-countries; the other four hosts publish the same shape on their own origin). Not required by the demos.
  flows:
    authorizationCode:
      authorizationUrl: https://demo-countries.sidetrip.ai/oauth/authorize
      scopes:
        mcp:read: Read access to the MCP server (scopes_supported in metadata)
      tokenUrl: https://demo-countries.sidetrip.ai/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://demo-countries.sidetrip.ai/oauth/register
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: sidetrip-ai-authentication
source_filename: sidetrip-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://demo-countries.sidetrip.ai/.well-known/oauth-authorization-server\n- https://demo-countries.sidetrip.ai/.well-known/oauth-protected-resource\n- https://demo-countries.sidetrip.ai/mcp\nsummary: The five demo MCP servers answer initialize and tools/list anonymously. Each host also publishes RFC 8414 authorization-server and RFC 9728 protected-resource metadata for OAuth 2.x authorization\n  code with PKCE (S256), refresh tokens and dynamic client registration, scope mcp:read.\nschemes:\n- name: none\n  type: none\n  description: 'Demo connectors are keyless: tools/list and tool calls need no credential (probed 2026-12-24).'\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://demo-countries.sidetrip.ai/oauth/authorize\n      tokenUrl: https://demo-countries.sidetrip.ai/oauth/token\n      scopes:\n        mcp:read: Read access to the MCP server (scopes_supported in metadata)\n\
  \  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  registration_endpoint: https://demo-countries.sidetrip.ai/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  client_id_metadata_document_supported: true\n  description: Advertised in well-known metadata on each demo host (shown for demo-countries; the other four hosts publish the same shape on their own origin). Not required by the demos.\ndocs: https://connect.sidetrip.ai/guides/remote-mcp-hosting-and-oauth\n"
source_yaml_url: https://artifacts.apis.io/sidetrip-ai/authentication/sidetrip-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- AI Agents
- Connectors
- Integration
---
