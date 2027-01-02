---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AI Media Suite Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Media Suite declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AI Media Suite
provider_slug: aimediasuite-com
scheme_count: 1
schemes:
- applies_to: https://aimediasuite.com/mcp
  authorization_endpoint: https://aimediasuite.com/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://aimediasuite.com
  jwks_uri: https://aimediasuite.com/api/auth/mcp/jwks
  name: oauth2
  note: Endpoints read from the published authorization-server metadata; none of them were called.
  pkce:
  - S256
  registration_endpoint: https://aimediasuite.com/api/auth/mcp/register
  revocation_endpoint: https://aimediasuite.com/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://aimediasuite.com/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: aimediasuite-com-authentication
source_filename: aimediasuite-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aimediasuite.com/.well-known/oauth-protected-resource\n- https://aimediasuite.com/.well-known/oauth-authorization-server\n- https://aimediasuite.com/mcp-server\ndocs: https://aimediasuite.com/mcp-server\nsummary: The MCP server at https://aimediasuite.com/mcp accepts an OAuth 2.1 bearer token in the Authorization header; clients discover the authorization server via the protected-resource metadata, register\n  by Client ID Metadata Document or dynamic registration, and sign the user in with authorization code + PKCE.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://aimediasuite.com/mcp\n  bearer_methods:\n  - header\n  issuer: https://aimediasuite.com\n  authorization_endpoint: https://aimediasuite.com/api/auth/mcp/authorize\n  token_endpoint: https://aimediasuite.com/api/auth/mcp/token\n  registration_endpoint: https://aimediasuite.com/api/auth/mcp/register\n  revocation_endpoint: https://aimediasuite.com/api/auth/mcp/revoke\n\
  \  jwks_uri: https://aimediasuite.com/api/auth/mcp/jwks\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  note: Endpoints read from the published authorization-server metadata; none of them were called.\n"
source_yaml_url: https://artifacts.apis.io/aimediasuite-com/authentication/aimediasuite-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- Voice
- Text-to-Speech
- Media
- MCP
---
