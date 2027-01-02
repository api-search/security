---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Nearia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nearia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nearia
provider_slug: nearia-io
scheme_count: 2
schemes:
- bearer_methods:
  - header
  dynamic_client_registration: https://shilpa.nearia.io/oauth/register
  evidence: https://shilpa.nearia.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://shilpa.nearia.io/oauth/authorize
      refreshUrl: https://shilpa.nearia.io/oauth/token
      scopes:
        read: read (scope name as advertised; no description published)
        write: write (scope name as advertised; no description published)
      tokenUrl: https://shilpa.nearia.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  revocation_endpoint: https://shilpa.nearia.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- description: Personal token created in Shilpa for connecting Claude, Cursor, VS Code and similar apps; shown once after creation and stored server-side only in irreversible form. Grants reading design documents and tasks and updating tasks only.
  evidence: https://shilpa.nearia.io/security
  name: personal-token
  scheme: bearer
  type: http
slug: nearia-io-authentication
source_filename: nearia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://shilpa.nearia.io/.well-known/oauth-authorization-server\n- https://shilpa.nearia.io/.well-known/oauth-protected-resource/mcp\n- https://shilpa.nearia.io/mcp\n- https://shilpa.nearia.io/security\ndocs: https://shilpa.nearia.io/security\nsummary:\n  api: Shilpa MCP Server\n  primary: oauth2\n  note: OAuth 2.0 authorization server metadata (RFC 8414) and protected resource metadata (RFC 9728) served anonymously; MCP endpoint answers 401 with a resource_metadata challenge.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://shilpa.nearia.io/oauth/authorize\n      tokenUrl: https://shilpa.nearia.io/oauth/token\n      refreshUrl: https://shilpa.nearia.io/oauth/token\n      scopes:\n        read: read (scope name as advertised; no description published)\n        write: write (scope name as advertised; no description published)\n  pkce:\n  - S256\n  grant_types:\n  -\
  \ authorization_code\n  - refresh_token\n  dynamic_client_registration: https://shilpa.nearia.io/oauth/register\n  revocation_endpoint: https://shilpa.nearia.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  evidence: https://shilpa.nearia.io/.well-known/oauth-authorization-server\n- name: personal-token\n  type: http\n  scheme: bearer\n  description: Personal token created in Shilpa for connecting Claude, Cursor, VS Code and similar apps; shown once after creation and stored server-side only in irreversible form. Grants reading design documents and tasks and updating tasks only.\n  evidence: https://shilpa.nearia.io/security\n"
source_yaml_url: https://artifacts.apis.io/nearia-io/authentication/nearia-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Project Management
- Software Agencies
- Requirements
- Invoicing
- MCP
- OAuth
- Artificial Intelligence
- Japan
- Developer Tools
---
