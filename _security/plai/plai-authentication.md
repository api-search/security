---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Plai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Plai
provider_slug: plai
scheme_count: 1
schemes:
- applies_to: https://agents.plai.io/mcp
  bearer_methods:
  - header
  dpop_signing_alg_values:
  - ES256
  - Ed25519
  - EdDSA
  flows:
    authorizationCode:
      authorizationUrl: https://agents.plai.io/auth
      refreshUrl: https://agents.plai.io/token
      scopes:
      - reports:read
      - creatives:generate
      - campaigns:write
      - budget:write
      tokenUrl: https://agents.plai.io/token
  name: plai-mcp-oauth
  openid_connect: https://agents.plai.io/.well-known/openid-configuration
  pkce: S256
  pushed_authorization_request_endpoint: https://agents.plai.io/request
  registration_endpoint: https://agents.plai.io/reg
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  - client_secret_basic
  - client_secret_post
  type: oauth2
slug: plai-authentication
source_filename: plai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://agents.plai.io/.well-known/oauth-authorization-server\n- https://agents.plai.io/.well-known/oauth-protected-resource/mcp\ndocs: https://help.plai.io/connect-claude-or-chatgpt-to-plai\nsummary: The only public machine surface is Plai's remote MCP server, protected by OAuth 2.1-style authorization-code flow with PKCE (S256), dynamic client registration and client ID metadata documents, issued by https://agents.plai.io. Bearer tokens are sent in the Authorization header. No public REST API or API-key scheme is documented (the pricing page lists \"API & MCP\" under the Custom, contact-sales tier).\nschemes:\n- name: plai-mcp-oauth\n  type: oauth2\n  applies_to: https://agents.plai.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://agents.plai.io/auth\n      tokenUrl: https://agents.plai.io/token\n      refreshUrl: https://agents.plai.io/token\n      scopes:\n      - reports:read\n      - creatives:generate\n\
  \      - campaigns:write\n      - budget:write\n  pkce: S256\n  registration_endpoint: https://agents.plai.io/reg\n  pushed_authorization_request_endpoint: https://agents.plai.io/request\n  bearer_methods: [header]\n  token_endpoint_auth_methods: [none, private_key_jwt, client_secret_basic, client_secret_post]\n  dpop_signing_alg_values: [ES256, Ed25519, EdDSA]\n  openid_connect: https://agents.plai.io/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/plai/authentication/plai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Artificial Intelligence
- Marketing
- Digital Advertising
- White Label
- MCP
- Agencies
---
