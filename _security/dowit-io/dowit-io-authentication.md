---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dowit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dowit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dowit
provider_slug: dowit-io
scheme_count: 1
schemes:
- authorizationUrl: https://dowit.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence:
  - https://dowit.io/.well-known/oauth-authorization-server
  - https://dowit.io/.well-known/oauth-protected-resource
  - https://dowit.io/mcp
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://dowit.io
  name: oauth2
  note: Endpoints read from the published authorization-server metadata; not called.
  pkce: S256
  registrationUrl: https://dowit.io/oauth/register
  scopes:
  - dowit
  tokenUrl: https://dowit.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: dowit-io-authentication
source_filename: dowit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dowit authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://dowit.io/mcp\ndocs: https://dowit.io/en/security\nsummary: 'The Dowit MCP server is protected by OAuth 2.1 authorization code flow with PKCE (S256), dynamic client registration and refresh tokens; one token belongs to one workspace. Public clients (token_endpoint_auth_methods_supported: none). App sign-in itself is passwordless (Google, Microsoft or an e-mailed login link).'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://dowit.io\n  authorizationUrl: https://dowit.io/oauth/authorize\n  tokenUrl: https://dowit.io/oauth/token\n  registrationUrl: https://dowit.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  scopes:\n  - dowit\n  evidence:\n  - https://dowit.io/.well-known/oauth-authorization-server\n\
  \  - https://dowit.io/.well-known/oauth-protected-resource\n  - https://dowit.io/mcp\n  note: Endpoints read from the published authorization-server metadata; not called.\n"
source_yaml_url: https://artifacts.apis.io/dowit-io/authentication/dowit-io-authentication.yml
summary_line: 1 scheme
tags:
- Time Tracking
- Freelancers
- Productivity
- Task Management
- Calendar
- Invoicing
- MCP
- AI Agents
- Company
---
