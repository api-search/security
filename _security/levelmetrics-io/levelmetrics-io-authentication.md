---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LevelMetrics Authentication
name_suffix: Authentication
oauth_flows: []
overview: LevelMetrics declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LevelMetrics
provider_slug: levelmetrics-io
scheme_count: 2
schemes:
- applies_to: https://levelmetrics.io/api/mcp
  authorization_url: https://levelmetrics.io/api/auth/oauth2/authorize
  bearer_methods:
  - header
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  evidence: Read from the served OAuth protected-resource and authorization-server metadata documents (HTTP 200, 2026-12-25).
  flows:
  - authorization_code
  - client_credentials
  - refresh_token
  issuer: https://levelmetrics.io/api/auth
  name: oauth2
  registration_url: https://levelmetrics.io/api/auth/oauth2/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  token_url: https://levelmetrics.io/api/auth/oauth2/token
  type: oauth2
- applies_to: https://levelmetrics.io/api/mcp
  header: Authorization
  in: header
  name: api-key
  quote: 'The other way is an API key: create one at /app/api-keys and send it as a Bearer header, for clients that take a header.'
  scheme: bearer
  type: http
slug: levelmetrics-io-authentication
source_filename: levelmetrics-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://levelmetrics.io/docs/mcp\n- https://levelmetrics.io/.well-known/oauth-protected-resource\n- https://levelmetrics.io/.well-known/oauth-authorization-server\ndocs: https://levelmetrics.io/docs/mcp\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://levelmetrics.io/api/mcp\n  flows:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  authorization_url: https://levelmetrics.io/api/auth/oauth2/authorize\n  token_url: https://levelmetrics.io/api/auth/oauth2/token\n  registration_url: https://levelmetrics.io/api/auth/oauth2/register\n  issuer: https://levelmetrics.io/api/auth\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  bearer_methods:\n  - header\n  dpop_signing_alg_values_supported:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  evidence: Read\
  \ from the served OAuth protected-resource and authorization-server metadata documents (HTTP 200, 2026-12-25).\n- name: api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: https://levelmetrics.io/api/mcp\n  quote: 'The other way is an API key: create one at /app/api-keys and send it as a Bearer header, for clients that take a header.'\nsummary: The LevelMetrics MCP server accepts OAuth 2.x sign-in (browser flow, dynamic client registration advertised) or a user-created API key sent as a Bearer token.\n"
source_yaml_url: https://artifacts.apis.io/levelmetrics-io/authentication/levelmetrics-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Games
- Steam
- Market Research
- Analytics
- MCP
- Game Development
- AI Agents
---
