---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lenko Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lenko secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Lenko
provider_slug: lenko-io
scheme_count: 1
schemes:
- applies_to: https://api.lenko.io/mcp
  authorization_server: https://clerk.lenko.io
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  description: The Lenko MCP connector signs users in with their Lenko account (sign in, then choose Allow). Bearer token in the Authorization header.
  dynamic_client_registration: https://clerk.lenko.io/oauth/register
  grant_types_supported:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  metadata: https://clerk.lenko.io/.well-known/oauth-authorization-server
  name: lenkoOAuth
  note: Read from the published discovery documents (GET only); token and registration endpoints were not called.
  protected_resource_metadata: https://api.lenko.io/.well-known/oauth-protected-resource
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: lenko-io-authentication
source_filename: lenko-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.lenko.io/.well-known/oauth-protected-resource\ndocs: https://www.lenko.io/ai\nsummary:\n  types: [oauth2]\nschemes:\n- name: lenkoOAuth\n  type: oauth2\n  applies_to: https://api.lenko.io/mcp\n  description: The Lenko MCP connector signs users in with their Lenko account (sign in, then choose Allow). Bearer token in the Authorization header.\n  authorization_server: https://clerk.lenko.io\n  metadata: https://clerk.lenko.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.lenko.io/.well-known/oauth-protected-resource\n  bearer_methods_supported: [header]\n  grant_types_supported: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  code_challenge_methods_supported: [S256]\n  dynamic_client_registration: https://clerk.lenko.io/oauth/register\n  token_endpoint_auth_methods_supported: [client_secret_basic, none, client_secret_post]\n  note: Read from\
  \ the published discovery documents (GET only); token and registration endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/lenko-io/authentication/lenko-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Bookmarks
- Design
- Collection
- MCP
- Productivity
- Browser Extension
---
