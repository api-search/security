---
anonymous_access: false
api_key_in: []
api_specs:
- filename: doc2video-io-openapi-generated.yml
  format: yaml
  label: doc2video API
  slug: doc2video-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doc2video-io/openapi/_ae-authored/doc2video-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Doc2Video Authentication
name_suffix: Authentication
oauth_flows: []
overview: Doc2Video declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Doc2Video
provider_slug: doc2video-io
scheme_count: 3
schemes:
- applies_to: https://doc2video.io/api/v1
  format: Bearer d2v_…
  header: Authorization
  key_prefix: d2v_
  name: bearerApiKey
  note: Keys have full access to the account, are stored hashed, can be revoked from the dashboard, and cannot create more keys. Up to 10 active per account.
  scheme: bearer
  type: http-bearer
- endpoints:
    device: POST /auth/device
    token: POST /auth/device/token
  flow: device_authorization
  name: deviceLogin
  note: Returns an API key exactly once after the user approves at verification_uri_complete (e.g. https://doc2video.io/connect?code=...). Starting a login is rate-limited per IP.
  standard: RFC 8628
  type: oauth2
- applies_to: https://doc2video.io/mcp
  authorization_endpoint: https://doc2video.io/oauth/authorize
  flow: authorization_code
  name: mcpOAuth
  note: Clients identify with a Client ID Metadata Document URL or register dynamically (RFC 7591). Resource indicator (RFC 8707) is https://doc2video.io/mcp.
  pkce: S256
  registration_endpoint: https://doc2video.io/oauth/register
  revocation_endpoint: https://doc2video.io/oauth/revoke
  scopes:
  - d2v
  - offline_access
  token_endpoint: https://doc2video.io/oauth/token
  token_lifetime: Access tokens last an hour; refresh tokens last 60 days and work once
  type: oauth2
slug: doc2video-io-authentication
source_filename: doc2video-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://unpkg.com/doc2video@0.2.3/API.md\n- https://doc2video.io/.well-known/oauth-authorization-server\n- https://doc2video.io/.well-known/oauth-protected-resource\ndocs: https://unpkg.com/doc2video@0.2.3/API.md\nnote: API.md and README.md ship inside the npm package 'doc2video' (homepage https://doc2video.io, repository github.com/doc2video/cli),\n  and doc2video.io's own OAuth metadata names github.com/doc2video/cli as service_documentation; unpkg is only the\n  CDN mirror of that provider-published package.\nsummary: 'REST API: Bearer API key (prefix d2v_) on every request, obtained by RFC 8628 device login or created\n  on the dashboard. Hosted MCP server: OAuth 2.1 authorization code + PKCE (S256), access tokens only valid at /mcp;\n  /mcp also accepts a d2v_ API key.'\nschemes:\n- name: bearerApiKey\n  type: http-bearer\n  scheme: bearer\n  applies_to: https://doc2video.io/api/v1\n  header: Authorization\n  format:\
  \ Bearer d2v_…\n  key_prefix: d2v_\n  note: Keys have full access to the account, are stored hashed, can be revoked from the dashboard, and cannot create\n    more keys. Up to 10 active per account.\n- name: deviceLogin\n  type: oauth2\n  flow: device_authorization\n  standard: RFC 8628\n  endpoints:\n    device: POST /auth/device\n    token: POST /auth/device/token\n  note: Returns an API key exactly once after the user approves at verification_uri_complete (e.g. https://doc2video.io/connect?code=...).\n    Starting a login is rate-limited per IP.\n- name: mcpOAuth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  applies_to: https://doc2video.io/mcp\n  authorization_endpoint: https://doc2video.io/oauth/authorize\n  token_endpoint: https://doc2video.io/oauth/token\n  registration_endpoint: https://doc2video.io/oauth/register\n  revocation_endpoint: https://doc2video.io/oauth/revoke\n  scopes:\n  - d2v\n  - offline_access\n  token_lifetime: Access tokens last an hour; refresh\
  \ tokens last 60 days and work once\n  note: Clients identify with a Client ID Metadata Document URL or register dynamically (RFC 7591). Resource indicator\n    (RFC 8707) is https://doc2video.io/mcp.\n"
source_yaml_url: https://artifacts.apis.io/doc2video-io/authentication/doc2video-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Generative AI
- Documents
- MCP
- Content Creation
---
