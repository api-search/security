---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: FirmOps Authentication
name_suffix: Authentication
oauth_flows: []
overview: FirmOps declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FirmOps
provider_slug: firmops-io
scheme_count: 1
schemes:
- authorization_endpoint: https://clerk.firmops.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_endpoint: https://clerk.firmops.io/oauth/device_authorization
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  identity_providers_documented:
  - Google
  - one-time email code
  issuer: https://clerk.firmops.io
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://clerk.firmops.io/oauth/register
  revocation_endpoint: https://clerk.firmops.io/oauth/token/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://clerk.firmops.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: firmops-io-authentication
source_filename: firmops-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.firmops.io/.well-known/oauth-protected-resource\n- https://mcp.firmops.io/.well-known/oauth-authorization-server\n- https://firmops.io/mcp\ndocs: https://firmops.io/mcp\nsummary: The FirmOps MCP server at https://mcp.firmops.io/mcp is an OAuth 2.0 protected resource (RFC 9728 metadata) whose authorization server is Clerk at https://clerk.firmops.io. Users sign in as themselves with Google or a one-time email code; bearer tokens are sent in the Authorization header. Dynamic client registration and client ID metadata documents are supported, PKCE uses S256. Anonymous calls reach only the fictional public sample tools.\nschemes:\n- name: oauth2\n  type: oauth2\n  bearer_methods:\n  - header\n  issuer: https://clerk.firmops.io\n  authorization_endpoint: https://clerk.firmops.io/oauth/authorize\n  token_endpoint: https://clerk.firmops.io/oauth/token\n  revocation_endpoint: https://clerk.firmops.io/oauth/token/revoke\n\
  \  device_authorization_endpoint: https://clerk.firmops.io/oauth/device_authorization\n  registration_endpoint: https://clerk.firmops.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - none\n  - client_secret_post\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  client_id_metadata_document_supported: true\n  identity_providers_documented:\n  - Google\n  - one-time email code\n"
source_yaml_url: https://artifacts.apis.io/firmops-io/authentication/firmops-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Legal
- Law Firms
- MCP
- AI Agents
- Practice Management
- Personal Injury
- Automation
---
