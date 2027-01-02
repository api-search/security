---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Paces Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paces declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Paces
provider_slug: paces
scheme_count: 2
schemes:
- applies_to: https://docs.paces.com/mcp
  authorization_endpoint: https://docs.paces.com/mcp/oauth/authorize
  code_challenge_methods_supported:
  - S256
  dynamic_client_registration: true
  grant_types_supported:
  - authorization_code
  - client_credentials
  - refresh_token
  issuer: https://docs.paces.com/mcp/oauth
  name: Paces MCP OAuth
  note: Read from the published RFC 8414 metadata only; none of these endpoints were called. The MCP blog post says the assistant connects with the user's Paces login and inherits that user's Paces permissions.
  registration_endpoint: https://docs.paces.com/mcp/oauth/register
  token_endpoint: https://docs.paces.com/mcp/oauth/token
  token_endpoint_auth_methods_supported:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to: https://docs.paces.com/
  name: Documentation access code
  note: The "Paces API" documentation site redirects to /login and asks for an access code ("To gain access to this doc, provide your access code below").
  type: access-code
slug: paces-authentication
source_filename: paces-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://docs.paces.com/.well-known/oauth-authorization-server\n- https://docs.paces.com/.well-known/oauth-protected-resource/mcp\n- https://www.paces.com/post/why-we-built-the-paces-mcp\nschemes:\n- name: Paces MCP OAuth\n  type: oauth2\n  applies_to: https://docs.paces.com/mcp\n  issuer: https://docs.paces.com/mcp/oauth\n  authorization_endpoint: https://docs.paces.com/mcp/oauth/authorize\n  token_endpoint: https://docs.paces.com/mcp/oauth/token\n  registration_endpoint: https://docs.paces.com/mcp/oauth/register\n  grant_types_supported: [authorization_code, client_credentials, refresh_token]\n  token_endpoint_auth_methods_supported: [none, client_secret_post, client_secret_basic]\n  code_challenge_methods_supported: [S256]\n  dynamic_client_registration: true\n  note: Read from the published RFC 8414 metadata only; none of these endpoints were called. The MCP blog post says the assistant connects with the user's Paces login\
  \ and inherits that user's Paces permissions.\n- name: Documentation access code\n  type: access-code\n  applies_to: https://docs.paces.com/\n  note: The \"Paces API\" documentation site redirects to /login and asks for an access code (\"To gain access to this doc, provide your access code below\").\n"
source_yaml_url: https://artifacts.apis.io/paces/authentication/paces-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Energy
- Renewable Energy
- Data Center
- Site Selection
- Permitting
- Geospatial
- MCP
- Artificial Intelligence
---
