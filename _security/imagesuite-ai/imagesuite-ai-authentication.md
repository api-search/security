---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ImageSuite Authentication
name_suffix: Authentication
oauth_flows: []
overview: ImageSuite declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ImageSuite
provider_slug: imagesuite-ai
scheme_count: 3
schemes:
- authorizationUrl: https://imagesuite.ai/api/auth/mcp/authorize
  client_id_metadata_document_supported: true
  evidence: https://imagesuite.ai/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registrationUrl: https://imagesuite.ai/api/auth/mcp/register
  revocationUrl: https://imagesuite.ai/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  tokenUrl: https://imagesuite.ai/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- evidence: https://imagesuite.ai/.well-known/openid-configuration
  name: openIdConnect
  openIdConnectUrl: https://imagesuite.ai/.well-known/openid-configuration
  type: openIdConnect
- evidence: https://imagesuite.ai/mcp-server
  header: Authorization
  in: header
  name: apiKeyBearer
  note: API keys come with the Atelier plan; a key on a plan without API access gets 403.
  scheme: bearer
  type: http
slug: imagesuite-ai-authentication
source_filename: imagesuite-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://imagesuite.ai/mcp-server\n- https://imagesuite.ai/.well-known/oauth-authorization-server\n- https://imagesuite.ai/.well-known/oauth-protected-resource\ndocs: https://imagesuite.ai/mcp-server\nsummary: The ImageSuite MCP server accepts an OAuth 2.1 bearer token (authorization code + PKCE S256, consent screen,\n  token audience https://imagesuite.ai/mcp) or, for scripts and headless agents on the Atelier plan, an API key\n  from Settings -> API keys sent as a bearer header.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://imagesuite.ai/api/auth/mcp/authorize\n  tokenUrl: https://imagesuite.ai/api/auth/mcp/token\n  revocationUrl: https://imagesuite.ai/api/auth/mcp/revoke\n  registrationUrl: https://imagesuite.ai/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  grant_types:\n\
  \  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  evidence: https://imagesuite.ai/.well-known/oauth-authorization-server\n- name: openIdConnect\n  type: openIdConnect\n  openIdConnectUrl: https://imagesuite.ai/.well-known/openid-configuration\n  evidence: https://imagesuite.ai/.well-known/openid-configuration\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  note: API keys come with the Atelier plan; a key on a plan without API access gets 403.\n  evidence: https://imagesuite.ai/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/imagesuite-ai/authentication/imagesuite-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Editing
- Background Removal
- MCP
- Generative AI
---
