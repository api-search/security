---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clipwave-io-account-api-openapi.yml
  format: yaml
  label: ManyMotions Account API
  slug: clipwave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-account-api-openapi.yml
- filename: clipwave-io-gpt-api-openapi.yml
  format: yaml
  label: ManyMotions Gpt API
  slug: clipwave-io-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-gpt-api-openapi.yml
- filename: clipwave-io-image-api-openapi.yml
  format: yaml
  label: ManyMotions Image API
  slug: clipwave-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-image-api-openapi.yml
- filename: clipwave-io-jobs-api-openapi.yml
  format: yaml
  label: ManyMotions Jobs API
  slug: clipwave-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-jobs-api-openapi.yml
- filename: clipwave-io-media-studio-api-openapi.yml
  format: yaml
  label: ManyMotions Media Studio API
  slug: clipwave-io-media-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-media-studio-api-openapi.yml
- filename: clipwave-io-models-api-openapi.yml
  format: yaml
  label: ManyMotions Models API
  slug: clipwave-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-models-api-openapi.yml
- filename: clipwave-io-video-api-openapi.yml
  format: yaml
  label: ManyMotions Video API
  slug: clipwave-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-video-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ManyMotions Authentication
name_suffix: Authentication
oauth_flows: []
overview: ManyMotions declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ManyMotions
provider_slug: clipwave-io
scheme_count: 2
schemes:
- applies_to:
  - REST API /api/v1
  - hosted MCP server https://manymotions.com/api/mcp
  errors:
    missing_or_invalid: 401
    missing_scope: 403
    revoked: 401
  format: 'Authorization: Bearer cw_live_<32 base64url chars>'
  header: Authorization
  in: header
  key_prefix: cw_live_
  name: bearerApiKey
  revocation: immediate, from Dashboard -> API Keys
  scheme: bearer
  source: https://manymotions.com/docs/api/authentication
  storage: provider stores only a SHA-256 hash; the plaintext is shown exactly once at creation
  type: http
- applies_to:
  - hosted MCP server https://manymotions.com/api/mcp
  - MCP app endpoints
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://manymotions.com/oauth/authorize
      pkce: S256
      registrationUrl: https://manymotions.com/oauth/register
      scopes:
      - media_forge:read
      - media_forge:write
      tokenUrl: https://manymotions.com/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  source: https://manymotions.com/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: clipwave-io-authentication
source_filename: clipwave-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://manymotions.com/docs/api/authentication\ndocs: https://manymotions.com/docs/api/authentication\nsummary: The REST API uses Bearer API keys (cw_live_ prefix) created in the dashboard, each carrying scopes. The hosted MCP server accepts the same Bearer key or OAuth 2.0 authorization code with PKCE and dynamic client registration.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer cw_live_<32 base64url chars>'\n  key_prefix: cw_live_\n  applies_to: [REST API /api/v1, hosted MCP server https://manymotions.com/api/mcp]\n  storage: provider stores only a SHA-256 hash; the plaintext is shown exactly once at creation\n  revocation: immediate, from Dashboard -> API Keys\n  errors: {missing_or_invalid: 401, revoked: 401, missing_scope: 403}\n  source: https://manymotions.com/docs/api/authentication\n- name: oauth2\n  type: oauth2\n  applies_to:\
  \ [hosted MCP server https://manymotions.com/api/mcp, MCP app endpoints]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://manymotions.com/oauth/authorize\n      tokenUrl: https://manymotions.com/oauth/token\n      registrationUrl: https://manymotions.com/oauth/register\n      pkce: S256\n      scopes: [media_forge:read, media_forge:write]\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  dynamic_client_registration: true\n  source: https://manymotions.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/clipwave-io/authentication/clipwave-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Video Editing
- Generative Media
- MCP
- Marketing
---
