---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Humanagement Authentication
name_suffix: Authentication
oauth_flows: []
overview: Humanagement declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Humanagement
provider_slug: humanagement-io
scheme_count: 1
schemes:
- applies_to: https://mcp.humanagement.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://mcp.humanagement.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.humanagement.io/authorize
      refresh: true
      scopes:
      - mcp
      - offline_access
      tokenUrl: https://mcp.humanagement.io/token
  issuer: https://mcp.humanagement.io
  name: Humanagement MCP OAuth
  pkce: S256
  session_note: sign-in session kept up to about 120 days of non-use per the help article
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: humanagement-io-authentication
source_filename: humanagement-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.humanagement.io/.well-known/oauth-authorization-server\n- https://mcp.humanagement.io/.well-known/oauth-protected-resource/mcp\n- https://help.humanagement.io/articles/public/humanagement/details/18028\ndocs: https://help.humanagement.io/articles/public/humanagement/details/18028\nsummary: The only documented programmatic surface is the remote MCP connector, protected by OAuth 2.0 authorization code + PKCE with dynamic client registration; users sign in with their normal Humanagement email and password. No public REST API key scheme is documented (the help center says an API \"likely\" exists; Zapier handles the login for the Zapier app).\nschemes:\n- name: Humanagement MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.humanagement.io/mcp\n  issuer: https://mcp.humanagement.io\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.humanagement.io/authorize\n      tokenUrl: https://mcp.humanagement.io/token\n\
  \      refresh: true\n      scopes: [mcp, offline_access]\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  dynamic_client_registration: https://mcp.humanagement.io/register\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  session_note: sign-in session kept up to about 120 days of non-use per the help article\n"
source_yaml_url: https://artifacts.apis.io/humanagement-io/authentication/humanagement-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Employee Training
- Knowledge Management
- LMS
- Compliance
- Human Resources
- MCP
- Software-as-a-Service
---
