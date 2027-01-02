---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Vobi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vobi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vobi
provider_slug: vobi
scheme_count: 1
schemes:
- discovery: https://api.vobi.com.br/.well-known/oauth-authorization-server
  dpop_signing_alg_values_supported:
  - ES256
  - Ed25519
  - EdDSA
  dynamic_client_registration: https://api.vobi.com.br/v2/oauth/reg
  flows:
    authorizationCode:
      authorizationUrl: https://api.vobi.com.br/v2/oauth/auth
      scopes:
        mcp: Access to the Vobi MCP resource
        openid: OpenID Connect sign-in
      tokenUrl: https://api.vobi.com.br/v2/oauth/token
  grant_types_supported:
  - implicit
  - authorization_code
  - refresh_token
  id_token_signing_alg_values_supported:
  - RS256
  issuer: https://api.vobi.com.br/v2/oauth
  name: vobi_oauth
  note: 'Read from Vobi''s published RFC 9728 / RFC 8414 discovery documents only; no authorization, token or registration endpoint was called. The feature page describes the user experience: sign in with the Vobi login and confirm with a code sent by e-mail; the assistant receives the same permissions as the user.'
  pkce: S256
  pushed_authorization_requests: https://api.vobi.com.br/v2/oauth/request
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: vobi-authentication
source_filename: vobi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.vobi.com.br/.well-known/oauth-protected-resource/mcp\n- https://api.vobi.com.br/.well-known/oauth-authorization-server\n- https://www.vobi.com.br/funcionalidades/mcp-da-vobi\ndocs: https://www.vobi.com.br/funcionalidades/mcp-da-vobi\napplies_to: Vobi MCP Server (https://api.vobi.com.br/mcp)\nschemes:\n- name: vobi_oauth\n  type: oauth2\n  issuer: https://api.vobi.com.br/v2/oauth\n  discovery: https://api.vobi.com.br/.well-known/oauth-authorization-server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.vobi.com.br/v2/oauth/auth\n      tokenUrl: https://api.vobi.com.br/v2/oauth/token\n      scopes:\n        mcp: Access to the Vobi MCP resource\n        openid: OpenID Connect sign-in\n  pkce: S256\n  grant_types_supported: [implicit, authorization_code, refresh_token]\n  token_endpoint_auth_methods_supported: [none]\n  dynamic_client_registration: https://api.vobi.com.br/v2/oauth/reg\n  pushed_authorization_requests:\
  \ https://api.vobi.com.br/v2/oauth/request\n  dpop_signing_alg_values_supported: [ES256, Ed25519, EdDSA]\n  id_token_signing_alg_values_supported: [RS256]\n  note: >-\n    Read from Vobi's published RFC 9728 / RFC 8414 discovery documents only; no authorization,\n    token or registration endpoint was called. The feature page describes the user experience:\n    sign in with the Vobi login and confirm with a code sent by e-mail; the assistant receives the\n    same permissions as the user.\n"
source_yaml_url: https://artifacts.apis.io/vobi/authentication/vobi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Construction
- Project Management
- Architecture
- Brazil
- MCP
- AI Agents
- Payments
---
