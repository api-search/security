---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Artificial Societies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Artificial Societies declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Artificial Societies
provider_slug: artificial-societies
scheme_count: 1
schemes:
- authorization_endpoint: https://signin.societies.ai/oauth2/authorize
  bearer_methods:
  - header
  device_authorization_endpoint: https://signin.societies.ai/oauth2/device_authorization
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  introspection_endpoint: https://signin.societies.ai/oauth2/introspection
  issuer: https://signin.societies.ai
  jwks_uri: https://signin.societies.ai/oauth2/jwks
  name: radiant_oauth
  pkce:
  - S256
  registration_endpoint: https://signin.societies.ai/oauth2/register
  revocation_endpoint: https://signin.societies.ai/oauth2/revoke
  scopes:
  - email
  - offline_access
  - openid
  - profile
  surface: https://mcp.societies.ai/mcp
  token_endpoint: https://signin.societies.ai/oauth2/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: artificial-societies-authentication
source_filename: artificial-societies-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://mcp.societies.ai/.well-known/oauth-authorization-server\n- https://mcp.societies.ai/.well-known/oauth-protected-resource/mcp\n- https://github.com/artificial-societies/radiant-claude-plugin#readme\ndocs: https://github.com/artificial-societies/radiant-claude-plugin#readme\nsummary: The only public programmatic surface, the Radiant MCP server, is protected by OAuth 2 against the Artificial\n  Societies authorization server signin.societies.ai (authorization code with PKCE S256, refresh tokens, device\n  code and token exchange; dynamic client registration and client ID metadata documents supported). Bearer tokens\n  are sent in the Authorization header. Users sign in with a Radiant account and choose an organisation.\nschemes:\n- name: radiant_oauth\n  type: oauth2\n  surface: https://mcp.societies.ai/mcp\n  issuer: https://signin.societies.ai\n  authorization_endpoint: https://signin.societies.ai/oauth2/authorize\n\
  \  token_endpoint: https://signin.societies.ai/oauth2/token\n  device_authorization_endpoint: https://signin.societies.ai/oauth2/device_authorization\n  registration_endpoint: https://signin.societies.ai/oauth2/register\n  introspection_endpoint: https://signin.societies.ai/oauth2/introspection\n  revocation_endpoint: https://signin.societies.ai/oauth2/revoke\n  jwks_uri: https://signin.societies.ai/oauth2/jwks\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  scopes:\n  - email\n  - offline_access\n  - openid\n  - profile\n"
source_yaml_url: https://artifacts.apis.io/artificial-societies/authentication/artificial-societies-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Market Research
- Synthetic Personas
- Simulation
- Surveys
- MCP
---
