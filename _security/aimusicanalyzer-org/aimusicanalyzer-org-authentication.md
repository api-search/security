---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AIMusicAnalyzer.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIMusicAnalyzer.org declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AIMusicAnalyzer.org
provider_slug: aimusicanalyzer-org
scheme_count: 2
schemes:
- applies_to: https://aimusicanalyzer.org/mcp
  authorization_url: https://aimusicanalyzer.org/api/auth/mcp/authorize
  bearer_methods:
  - header
  discovery:
  - http_status: 200
    url: https://aimusicanalyzer.org/.well-known/oauth-protected-resource
  - http_status: 200
    url: https://aimusicanalyzer.org/.well-known/oauth-authorization-server
  - http_status: 200
    url: https://aimusicanalyzer.org/.well-known/openid-configuration
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: Documented flow - first request gets a 401 pointing at the OAuth metadata, the client registers, the user signs in on a PKCE page and approves the one app, and receives a token valid for https://aimusicanalyzer.org/mcp only, which refreshes itself and can be revoked. Endpoints read from published metadata; none were called.
  pkce: S256
  registration: Client ID Metadata Document (client_id_metadata_document_supported true) or dynamic client registration (registration_endpoint https://aimusicanalyzer.org/api/auth/mcp/register)
  revocation_url: https://aimusicanalyzer.org/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://aimusicanalyzer.org/api/auth/mcp/token
  type: oauth2
- id_token_signing_alg:
  - RS256
  name: openIdConnect
  openIdConnectUrl: https://aimusicanalyzer.org/.well-known/openid-configuration
  type: openIdConnect
slug: aimusicanalyzer-org-authentication
source_filename: aimusicanalyzer-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aimusicanalyzer.org/mcp-server\ndocs: https://aimusicanalyzer.org/mcp-server\nsummary: The only programmatic surface (the remote MCP server at https://aimusicanalyzer.org/mcp) uses OAuth\n  sign-in; the site states there are no API keys and a request carrying an sk_ key is answered 401.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  applies_to: https://aimusicanalyzer.org/mcp\n  authorization_url: https://aimusicanalyzer.org/api/auth/mcp/authorize\n  token_url: https://aimusicanalyzer.org/api/auth/mcp/token\n  revocation_url: https://aimusicanalyzer.org/api/auth/mcp/revoke\n  registration: Client ID Metadata Document (client_id_metadata_document_supported true) or dynamic client\n    registration (registration_endpoint https://aimusicanalyzer.org/api/auth/mcp/register)\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post,\
  \ none]\n  bearer_methods: [header]\n  scopes: [openid, profile, email, offline_access]\n  discovery:\n  - url: https://aimusicanalyzer.org/.well-known/oauth-protected-resource\n    http_status: 200\n  - url: https://aimusicanalyzer.org/.well-known/oauth-authorization-server\n    http_status: 200\n  - url: https://aimusicanalyzer.org/.well-known/openid-configuration\n    http_status: 200\n  note: Documented flow - first request gets a 401 pointing at the OAuth metadata, the client registers, the\n    user signs in on a PKCE page and approves the one app, and receives a token valid for https://aimusicanalyzer.org/mcp\n    only, which refreshes itself and can be revoked. Endpoints read from published metadata; none were called.\n- name: openIdConnect\n  type: openIdConnect\n  openIdConnectUrl: https://aimusicanalyzer.org/.well-known/openid-configuration\n  id_token_signing_alg: [RS256]\n"
source_yaml_url: https://artifacts.apis.io/aimusicanalyzer-org/authentication/aimusicanalyzer-org-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Music
- Audio Analysis
- Artificial Intelligence
- DJ Tools
- MCP
- BPM Detection
- Key Detection
---
