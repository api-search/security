---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Jetsettr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jetsettr declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Jetsettr
provider_slug: jetsettr-io
scheme_count: 1
schemes:
- applies_to: https://jetsettr.io/mcp
  authorization_url: https://jetsettr.io/oauth/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  registration_url: https://jetsettr.io/oauth/register
  revocation_url: https://jetsettr.io/oauth/revoke
  scopes:
  - jetsettr
  token_endpoint_auth_methods:
  - none
  token_url: https://jetsettr.io/oauth/token
  type: oauth2
slug: jetsettr-io-authentication
source_filename: jetsettr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://jetsettr.io/.well-known/oauth-authorization-server ; https://jetsettr.io/.well-known/oauth-protected-resource/mcp\n  ; https://jetsettr.io/support\ndocs: https://jetsettr.io/support\nsummary: The remote MCP server at https://jetsettr.io/mcp is an OAuth 2.0 protected resource. Clients discover the\n  authorization server through RFC 9728 protected-resource metadata, register dynamically (RFC 7591), and use the\n  authorization-code grant with PKCE S256 as public clients (token_endpoint_auth_method none). End users sign in\n  passwordless (emailed 6-digit code) or create a guest account during the consent step.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://jetsettr.io/oauth/authorize\n  token_url: https://jetsettr.io/oauth/token\n  registration_url: https://jetsettr.io/oauth/register\n  revocation_url: https://jetsettr.io/oauth/revoke\n  pkce:\n\
  \  - S256\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - jetsettr\n  applies_to: https://jetsettr.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/jetsettr-io/authentication/jetsettr-io-authentication.yml
summary_line: 1 scheme
tags:
- Travel
- Trips
- Social
- MCP
- AI Connectors
- Consumer
---
