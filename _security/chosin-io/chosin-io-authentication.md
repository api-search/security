---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Chosin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chosin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Chosin
provider_slug: chosin-io
scheme_count: 2
schemes:
- bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.chosin.io/oauth/authorize
      refreshUrl: https://api.chosin.io/oauth/token
      scopes:
      - wallet
      - payment
      - mandate
      - verdict
      - trust
      tokenUrl: https://api.chosin.io/oauth/token
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://api.chosin.io/oauth/register
  revocation_endpoint: https://api.chosin.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- description: 'Authorization: Bearer <connect token>, issued to agents set up in the Chosin console. Never ask a person for it (skill.md).'
  in: header
  name: connect-token
  scheme: bearer
  type: http
slug: chosin-io-authentication
source_filename: chosin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.chosin.io/.well-known/oauth-authorization-server; https://api.chosin.io/.well-known/oauth-protected-resource;\n  https://chosin.io/mcp; https://api.chosin.io/mcp/payments/skill.md\nsummary: 'The Chosin payments MCP is an OAuth 2.0 protected resource (RFC 9728) whose authorization server is api.chosin.io\n  (RFC 8414 metadata): authorization_code + refresh_token with PKCE S256 and dynamic client registration. Agents\n  created in the Chosin console may instead send a connect token as a Bearer header.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.chosin.io/oauth/authorize\n      tokenUrl: https://api.chosin.io/oauth/token\n      refreshUrl: https://api.chosin.io/oauth/token\n      scopes:\n      - wallet\n      - payment\n      - mandate\n      - verdict\n      - trust\n  pkce:\n  - S256\n  registration_endpoint: https://api.chosin.io/oauth/register\n\
  \  revocation_endpoint: https://api.chosin.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n- name: connect-token\n  type: http\n  scheme: bearer\n  in: header\n  description: 'Authorization: Bearer <connect token>, issued to agents set up in the Chosin console. Never ask\n    a person for it (skill.md).'\ndocs: https://chosin.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/chosin-io/authentication/chosin-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- AI Agents
- Agentic Commerce
- MCP
- Identity
- Stablecoins
- Authorization
---
