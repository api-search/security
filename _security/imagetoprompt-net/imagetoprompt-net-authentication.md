---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Image to Prompt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Image to Prompt declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Image to Prompt
provider_slug: imagetoprompt-net
scheme_count: 2
schemes:
- authorization_endpoint: https://imagetoprompt.net/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence:
  - https://imagetoprompt.net/.well-known/oauth-authorization-server
  - https://imagetoprompt.net/.well-known/oauth-protected-resource
  flows:
  - authorization_code
  - refresh_token
  jwks_uri: https://imagetoprompt.net/api/auth/mcp/jwks
  name: oauth2
  pkce: S256
  registration_endpoint: https://imagetoprompt.net/api/auth/mcp/register
  revocation_endpoint: https://imagetoprompt.net/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://imagetoprompt.net/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- id_token_signing_alg:
  - RS256
  issuer: https://imagetoprompt.net
  name: openIdConnect
  note: The authorization server metadata advertises openid scope, userinfo, jwks and RS256 ID tokens; no /.well-known/openid-configuration was probed.
  type: openIdConnect
  userinfo_endpoint: https://imagetoprompt.net/api/auth/mcp/userinfo
slug: imagetoprompt-net-authentication
source_filename: imagetoprompt-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://imagetoprompt.net/.well-known/oauth-authorization-server\ndocs: https://imagetoprompt.net/mcp-server\nsummary: The MCP server at https://imagetoprompt.net/mcp requires an OAuth 2.1 bearer token; the user signs in once through OAuth 2.1 (PKCE, consent screen). Dynamic client registration and client ID metadata documents are supported.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://imagetoprompt.net/api/auth/mcp/authorize\n  token_endpoint: https://imagetoprompt.net/api/auth/mcp/token\n  registration_endpoint: https://imagetoprompt.net/api/auth/mcp/register\n  revocation_endpoint: https://imagetoprompt.net/api/auth/mcp/revoke\n  jwks_uri: https://imagetoprompt.net/api/auth/mcp/jwks\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  client_id_metadata_document_supported: true\n  bearer_methods:\n\
  \  - header\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  evidence:\n  - https://imagetoprompt.net/.well-known/oauth-authorization-server\n  - https://imagetoprompt.net/.well-known/oauth-protected-resource\n- name: openIdConnect\n  type: openIdConnect\n  issuer: https://imagetoprompt.net\n  userinfo_endpoint: https://imagetoprompt.net/api/auth/mcp/userinfo\n  id_token_signing_alg:\n  - RS256\n  note: The authorization server metadata advertises openid scope, userinfo, jwks and RS256 ID tokens; no /.well-known/openid-configuration was probed.\n"
source_yaml_url: https://artifacts.apis.io/imagetoprompt-net/authentication/imagetoprompt-net-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Prompts
- Computer Vision
- MCP
- Alt Text
---
