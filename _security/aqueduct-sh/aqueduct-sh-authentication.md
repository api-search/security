---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Aqueduct Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aqueduct declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aqueduct
provider_slug: aqueduct-sh
scheme_count: 1
schemes:
- applies_to: https://mcp.aqueduct.sh
  authorization_url: https://api.aqueduct.sh/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence: https://api.aqueduct.sh/.well-known/oauth-authorization-server (HTTP 200)
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  jwks_uri: https://api.aqueduct.sh/oauth/jwks.json
  name: aqueduct-oauth
  pkce:
  - S256
  registration_url: https://api.aqueduct.sh/oauth/register
  scopes:
  - aqueduct
  token_endpoint_auth_methods:
  - none
  token_url: https://api.aqueduct.sh/oauth/token
  type: oauth2
slug: aqueduct-sh-authentication
source_filename: aqueduct-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource:\n- https://mcp.aqueduct.sh/.well-known/oauth-protected-resource\n- https://api.aqueduct.sh/.well-known/oauth-authorization-server\n- https://aqueduct.sh/docs/mcp\ndocs: https://aqueduct.sh/docs/mcp\nsummary: The Aqueduct MCP server is an OAuth 2.0 protected resource (RFC 9728) whose authorization server is https://api.aqueduct.sh\n  (RFC 8414 metadata). Clients sign in through the MCP client; manual, node_registry and node_source work without\n  sign-in.\nschemes:\n- name: aqueduct-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  authorization_url: https://api.aqueduct.sh/oauth/authorize\n  token_url: https://api.aqueduct.sh/oauth/token\n  registration_url: https://api.aqueduct.sh/oauth/register\n  jwks_uri: https://api.aqueduct.sh/oauth/jwks.json\n  client_id_metadata_document_supported: true\n  scopes:\n\
  \  - aqueduct\n  bearer_methods:\n  - header\n  applies_to: https://mcp.aqueduct.sh\n  evidence: https://api.aqueduct.sh/.well-known/oauth-authorization-server (HTTP 200)\n"
source_yaml_url: https://artifacts.apis.io/aqueduct-sh/authentication/aqueduct-sh-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Procedural Textures
- Materials
- 3D Graphics
- Game Development
- MCP
- Shaders
- Unreal Engine
---
