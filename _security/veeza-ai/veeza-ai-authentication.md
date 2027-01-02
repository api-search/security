---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Veeza AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veeza AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Veeza AI
provider_slug: veeza-ai
scheme_count: 1
schemes:
- applies_to: https://api.veeza.ai/mcp
  authorization_endpoint: https://api.veeza.ai/authorize
  evidence: https://api.veeza.ai/.well-known/oauth-protected-resource
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.veeza.ai/
  name: oauth2-authorization-code
  pkce:
  - S256
  registration_endpoint: https://api.veeza.ai/register
  revocation_endpoint: https://api.veeza.ai/revoke
  scopes: []
  token_endpoint: https://api.veeza.ai/token
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  type: oauth2
slug: veeza-ai-authentication
source_filename: veeza-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.veeza.ai/.well-known/oauth-authorization-server\nsummary: The only machine surface observed, an MCP endpoint at https://api.veeza.ai/mcp, is protected by OAuth 2.0 authorization code with PKCE, served by an authorization server on the same host that advertises dynamic client registration. Not documented on the provider's site.\nschemes:\n- name: oauth2-authorization-code\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://api.veeza.ai/\n  authorization_endpoint: https://api.veeza.ai/authorize\n  token_endpoint: https://api.veeza.ai/token\n  revocation_endpoint: https://api.veeza.ai/revoke\n  registration_endpoint: https://api.veeza.ai/register\n  grant_types: [authorization_code, refresh_token]\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_post, none]\n  scopes: []\n  applies_to: https://api.veeza.ai/mcp\n  evidence: https://api.veeza.ai/.well-known/oauth-protected-resource\nnote: Read from\
  \ the anonymous RFC 8414 / RFC 9728 metadata documents only; none of the listed endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/veeza-ai/authentication/veeza-ai-authentication.yml
summary_line: 1 scheme
tags:
- Visa Services
- Travel
- Artificial Intelligence
- Appointment Booking
- Tourist Visas
- Egypt
---
