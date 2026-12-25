---
anonymous_access: false
api_key_in: []
api_specs:
- filename: catcasa-io-agent-api-openapi.yml
  format: yaml
  label: CatCasa Agent API
  slug: catcasa-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catcasa-io/openapi/catcasa-io-agent-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CatCasa Authentication
name_suffix: Authentication
oauth_flows: []
overview: CatCasa secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CatCasa
provider_slug: catcasa-io
scheme_count: 2
schemes:
- description: Bearer token in the Authorization header (bearer_methods_supported ["header"] in the protected-resource metadata). Required for the search and availability tools on both the REST tool endpoints and the MCP endpoint.
  name: agent
  scheme: bearer
  sources:
  - openapi/catcasa-io-openapi.yml
  - https://catcasa.io/.well-known/oauth-protected-resource/api/agent/v1/mcp
  type: http
- description: OAuth 2.0 authorization server published via RFC 8414 metadata; public clients (token_endpoint_auth_methods_supported none) with PKCE S256 and dynamic client registration. The OpenAPI only declares http bearer; this flow is documented in well-known metadata and the AI connection page, not in the contract.
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://catcasa.io/api/agent/oauth/authorize
      refreshUrl: https://catcasa.io/api/agent/oauth/token
      scopes:
        rentals:read: Read access to CatCasa rental search and availability tools.
      tokenUrl: https://catcasa.io/api/agent/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://catcasa.io
  name: catcasa-oauth
  pkce: S256
  registration_endpoint: https://catcasa.io/api/agent/oauth/register
  revocation_endpoint: https://catcasa.io/api/agent/oauth/revoke
  sources:
  - https://catcasa.io/.well-known/oauth-authorization-server
  - https://catcasa.io/.well-known/oauth-protected-resource/api/agent/v1/mcp
  type: oauth2
slug: catcasa-io-authentication
source_filename: catcasa-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://catcasa.io/.well-known/oauth-authorization-server\ndocs: https://catcasa.io/ai?lang=en\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: agent\n  type: http\n  scheme: bearer\n  description: Bearer token in the Authorization header (bearer_methods_supported [\"header\"] in the protected-resource metadata). Required for the search and availability tools on both the REST tool endpoints and the MCP endpoint.\n  sources:\n  - openapi/catcasa-io-openapi.yml\n  - https://catcasa.io/.well-known/oauth-protected-resource/api/agent/v1/mcp\n- name: catcasa-oauth\n  type: oauth2\n  description: OAuth 2.0 authorization server published via RFC 8414 metadata; public clients (token_endpoint_auth_methods_supported none) with PKCE S256 and dynamic client registration. The OpenAPI only declares http bearer; this flow is documented in well-known metadata and the AI connection page, not in the contract.\n  issuer: https://catcasa.io\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://catcasa.io/api/agent/oauth/authorize\n      tokenUrl: https://catcasa.io/api/agent/oauth/token\n      refreshUrl: https://catcasa.io/api/agent/oauth/token\n      scopes:\n        rentals:read: Read access to CatCasa rental search and availability tools.\n  registration_endpoint: https://catcasa.io/api/agent/oauth/register\n  revocation_endpoint: https://catcasa.io/api/agent/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  dynamic_client_registration: true\n  sources:\n  - https://catcasa.io/.well-known/oauth-authorization-server\n  - https://catcasa.io/.well-known/oauth-protected-resource/api/agent/v1/mcp\nother_credentials:\n  note: The AI page links \"CLI, API and personal tokens\" to an account page (https://catcasa.io/account?mode=agent); personal tokens are mentioned but their format is not documented publicly. The account page was not fetched (account endpoints are out of bounds for\
  \ probing).\n"
source_yaml_url: https://artifacts.apis.io/catcasa-io/authentication/catcasa-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Real Estate
- Rentals
- Housing
- Student Housing
- Travel
- Search
- MCP
- AI Agents
---
