---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Avocart Authentication
name_suffix: Authentication
oauth_flows: []
overview: Avocart declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Avocart
provider_slug: avocart-io
scheme_count: 1
schemes:
- applies_to: https://avocart.io/mcp
  authorization_url: https://avocart.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://avocart.io
  name: avocart_oauth
  pkce: S256
  registration_url: https://avocart.io/oauth/register
  revocation_url: https://avocart.io/oauth/revoke
  scopes:
  - avocart
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://avocart.io/oauth/token
  type: oauth2
slug: avocart-io-authentication
source_filename: avocart-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://avocart.io/.well-known/oauth-authorization-server\n- https://avocart.io/.well-known/oauth-protected-resource/mcp\n- https://avocart.io/connect\ndocs: https://avocart.io/connect\nsummary: The Avocart MCP server is protected by OAuth 2.0 authorization code with PKCE (S256). Avocart is its own authorization server, supports dynamic client registration and client ID metadata documents,\n  and the end user approves each sign-in in the Avocart iPhone app.\nschemes:\n- name: avocart_oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://avocart.io\n  authorization_url: https://avocart.io/oauth/authorize\n  token_url: https://avocart.io/oauth/token\n  registration_url: https://avocart.io/oauth/register\n  revocation_url: https://avocart.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n\
  \  client_id_metadata_document_supported: true\n  scopes:\n  - avocart\n  bearer_methods:\n  - header\n  applies_to: https://avocart.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/avocart-io/authentication/avocart-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Meal Planning
- Nutrition
- Groceries
- Health
- MCP
- Consumer
- Mobile App
---
