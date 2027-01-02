---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Caspian Authentication
name_suffix: Authentication
oauth_flows: []
overview: Caspian declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Caspian
provider_slug: getcaspian-io
scheme_count: 1
schemes:
- authorization_endpoint: https://app.getcaspian.io/api/auth/oauth2/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.getcaspian.io/api/auth
  jwks_uri: https://app.getcaspian.io/api/auth/jwks
  metadata:
  - https://app.getcaspian.io/.well-known/oauth-authorization-server
  - https://app.getcaspian.io/.well-known/oauth-protected-resource/mcp
  - https://getcaspian.io/.well-known/oauth-protected-resource
  name: Caspian OAuth 2.1
  pkce: required
  registration_endpoint: https://app.getcaspian.io/api/auth/oauth2/register
  scopes:
  - caspian:read
  - caspian:write
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://app.getcaspian.io/api/auth/oauth2/token
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: getcaspian-io-authentication
source_filename: getcaspian-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.getcaspian.io/ai-assistants/connect-mcp.md\ndocs: https://docs.getcaspian.io/ai-assistants/connect-mcp\nsummary: >-\n  Caspian's only agent-facing surface, the remote MCP server at https://app.getcaspian.io/mcp, signs callers in with\n  OAuth 2.1 and PKCE. Assistants register themselves (dynamic client registration / client ID metadata documents), so\n  no API key, client ID or client secret is ever needed. The assistant acts as the signed-in user, in one workspace,\n  with that user's Caspian role.\nschemes:\n- type: oauth2\n  name: Caspian OAuth 2.1\n  flows: [authorization_code]\n  pkce: required\n  issuer: https://app.getcaspian.io/api/auth\n  authorization_endpoint: https://app.getcaspian.io/api/auth/oauth2/authorize\n  token_endpoint: https://app.getcaspian.io/api/auth/oauth2/token\n  registration_endpoint: https://app.getcaspian.io/api/auth/oauth2/register\n  jwks_uri: https://app.getcaspian.io/api/auth/jwks\n\
  \  token_endpoint_auth_methods_supported: [none]\n  client_id_metadata_document_supported: true\n  grant_types: [authorization_code, refresh_token]\n  bearer_methods: [header]\n  scopes: [caspian:read, caspian:write, openid, profile, email, offline_access]\n  metadata:\n  - https://app.getcaspian.io/.well-known/oauth-authorization-server\n  - https://app.getcaspian.io/.well-known/oauth-protected-resource/mcp\n  - https://getcaspian.io/.well-known/oauth-protected-resource\napi_keys: none — the docs state \"You never need an API key, a client ID or a client secret.\"\n"
source_yaml_url: https://artifacts.apis.io/getcaspian-io/authentication/getcaspian-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- IT Management
- Identity Governance
- Identity and Access Management
- Employee Onboarding
- Offboarding
- Mobile Device Management
- SaaS Management
- MCP
---
