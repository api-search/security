---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Gaugely Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gaugely declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Gaugely
provider_slug: gaugely-io
scheme_count: 2
schemes:
- authorization_url: https://gaugely.io/api/auth/oauth2/authorize
  client_id_metadata_document_supported: true
  dpop: true
  evidence: https://gaugely.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  scopes:
  - mcp:read
  - mcp:write
  - offline_access
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  token_url: https://gaugely.io/api/auth/oauth2/token
  type: oauth2
- evidence: https://gaugely.io/guides/connect-claude-chatgpt
  format: Bearer <your API key>
  header: Authorization
  in: header
  issued_at: Settings, then API & integrations
  name: apiKey
  scheme: bearer
  scope: An API key acts for the whole workspace with full access, so keep it secret and revoke it in Settings if it leaks.
  type: http
slug: gaugely-io-authentication
source_filename: gaugely-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://gaugely.io/guides/connect-claude-chatgpt\n- https://gaugely.io/.well-known/oauth-protected-resource/api/mcp/mcp\n- https://gaugely.io/.well-known/oauth-authorization-server\ndocs: https://gaugely.io/guides/connect-claude-chatgpt\nsummary: The Gaugely MCP server accepts OAuth 2.0 sign-in (authorization code + PKCE, discovered from the 401 challenge\n  and RFC 9728 protected-resource metadata) or a workspace API key sent as a Bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://gaugely.io/api/auth/oauth2/authorize\n  token_url: https://gaugely.io/api/auth/oauth2/token\n  pkce: S256\n  scopes:\n  - mcp:read\n  - mcp:write\n  - offline_access\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  client_id_metadata_document_supported: true\n  dpop: true\n  grant_types:\n  - authorization_code\n  - refresh_token\n\
  \  evidence: https://gaugely.io/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <your API key>\n  issued_at: Settings, then API & integrations\n  scope: An API key acts for the whole workspace with full access, so keep it secret and revoke it in Settings if\n    it leaks.\n  evidence: https://gaugely.io/guides/connect-claude-chatgpt\n"
source_yaml_url: https://artifacts.apis.io/gaugely-io/authentication/gaugely-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Hiring
- Recruiting
- AI Interviews
- Applicant Tracking
- MCP
- Human Resources
---
