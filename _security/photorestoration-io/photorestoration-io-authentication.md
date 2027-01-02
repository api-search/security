---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PhotoRestoration.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: PhotoRestoration.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PhotoRestoration.io
provider_slug: photorestoration-io
scheme_count: 2
schemes:
- client_id_metadata_document_supported: true
  evidence: https://photorestoration.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://photorestoration.io/api/auth/mcp/authorize
      refreshUrl: https://photorestoration.io/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://photorestoration.io/api/auth/mcp/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://photorestoration.io/api/auth/mcp/register
  resource: https://photorestoration.io/mcp
  revocation_endpoint: https://photorestoration.io/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- description: API key from Settings -> API keys, sent as a bearer token in place of the OAuth sign-in. Available on Cabinet Card and Silver Print.
  evidence: https://photorestoration.io/mcp-server
  name: apiKeyBearer
  scheme: bearer
  type: http
slug: photorestoration-io-authentication
source_filename: photorestoration-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://photorestoration.io/mcp-server\n- https://photorestoration.io/.well-known/oauth-authorization-server\n- https://photorestoration.io/.well-known/oauth-protected-resource\ndocs: https://photorestoration.io/mcp-server\nsummary: >-\n  The only programmatic surface is the remote MCP server at https://photorestoration.io/mcp. Interactive\n  clients use OAuth 2.0 authorization code with PKCE (S256), registering via dynamic client registration\n  or a Client ID Metadata Document; the token is valid only for the MCP resource. Scripts and agents\n  without a browser can send an API key from Settings -> API keys as a bearer token; keys come with the\n  Cabinet Card and Silver Print plans, and a key on a plan without API access gets a 403.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://photorestoration.io/api/auth/mcp/authorize\n      tokenUrl: https://photorestoration.io/api/auth/mcp/token\n\
  \      refreshUrl: https://photorestoration.io/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration_endpoint: https://photorestoration.io/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://photorestoration.io/api/auth/mcp/revoke\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  resource: https://photorestoration.io/mcp\n  evidence: https://photorestoration.io/.well-known/oauth-authorization-server\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: API key from Settings -> API keys, sent as a bearer token in place of the OAuth sign-in. Available on Cabinet Card and Silver Print.\n  evidence: https://photorestoration.io/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/photorestoration-io/authentication/photorestoration-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Photo Restoration
- Image Processing
- Artificial Intelligence
- MCP
- Colorization
- Consumer
---
