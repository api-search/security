---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prime-N Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prime-N declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Prime-N
provider_slug: alphabitcore-io
scheme_count: 2
schemes:
- authorizationUrl: https://primen.alphabitcore.io/oauth/authorize
  bearer_methods:
  - header
  docs_quote: Sign-in OAuth 2.1 with PKCE. Credentials are never passed as tool arguments.
  evidence: https://primen.alphabitcore.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://primen.alphabitcore.io
  name: oauth2
  pkce: S256
  registrationUrl: https://primen.alphabitcore.io/oauth/register
  revocationUrl: https://primen.alphabitcore.io/oauth/revoke
  scopes:
  - continuum
  - offline_access
  tokenUrl: https://primen.alphabitcore.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- evidence: https://primen.alphabitcore.io/mcp (HTTP 401 body, 2026-12-24)
  header: x-api-key
  in: header
  name: x-api-key
  note: 'Named only in the 401 response body: "send your personal Continuum key in the x-api-key header." Not described on the docs pages.'
  type: apiKey
slug: alphabitcore-io-authentication
source_filename: alphabitcore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://primen.alphabitcore.io/en/security.html\n- https://primen.alphabitcore.io/.well-known/oauth-authorization-server\n- https://primen.alphabitcore.io/.well-known/oauth-protected-resource\nsummary: The Prime-N MCP server requires a signed-in user. MCP clients use OAuth 2.1 authorization code with PKCE (S256) against the Prime-N authorization server, with dynamic client registration and public\n  clients (token endpoint auth none); the 401 challenge also allows a personal key in the x-api-key header. End users sign in to Prime-N with a Google account.\ndocs: https://primen.alphabitcore.io/en/security.html\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://primen.alphabitcore.io\n  authorizationUrl: https://primen.alphabitcore.io/oauth/authorize\n  tokenUrl: https://primen.alphabitcore.io/oauth/token\n  registrationUrl: https://primen.alphabitcore.io/oauth/register\n \
  \ revocationUrl: https://primen.alphabitcore.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - continuum\n  - offline_access\n  bearer_methods:\n  - header\n  evidence: https://primen.alphabitcore.io/.well-known/oauth-authorization-server\n  docs_quote: Sign-in OAuth 2.1 with PKCE. Credentials are never passed as tool arguments.\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  evidence: https://primen.alphabitcore.io/mcp (HTTP 401 body, 2026-12-24)\n  note: 'Named only in the 401 response body: \"send your personal Continuum key in the x-api-key header.\" Not described on the docs pages.'\n"
source_yaml_url: https://artifacts.apis.io/alphabitcore-io/authentication/alphabitcore-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Research
- Citations
- Literature Review
- MCP
- Artificial Intelligence
- Knowledge Management
---
