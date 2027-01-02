---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bezora-io-openapi-generated.yml
  format: yaml
  label: Bezora REST API
  slug: bezora-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezora-io/openapi/_ae-authored/bezora-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bezora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bezora declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bezora
provider_slug: bezora-io
scheme_count: 2
schemes:
- description: Scoped API key created in the API keys dashboard; keep it on your server only; credits are drawn from the workspace that owns the key.
  key_format: 'bz_live_ prefix (Authorization: Bearer bz_live_...)'
  name: bearerApiKey
  scheme: bearer
  surface: REST API and MCP
  type: http
- description: Claude.ai custom connectors and ChatGPT developer mode sign in through OAuth instead of a copied key (authorization server metadata published at /.well-known/oauth-authorization-server).
  flows:
    authorizationCode:
      authorizationUrl: https://bezora.io/oauth/authorize
      pkce: S256
      tokenUrl: https://bezora.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  registration_endpoint: https://bezora.io/oauth/register
  scopes:
  - ads:read
  - ads:write
  - billing:read
  surface: MCP (https://bezora.io/api/mcp)
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: bezora-io-authentication
source_filename: bezora-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bezora.io/docs/api\n- https://bezora.io/docs\n- https://bezora.io/.well-known/oauth-protected-resource\n- https://bezora.io/.well-known/oauth-authorization-server\ndocs: https://bezora.io/docs/api\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  surface: REST API and MCP\n  key_format: 'bz_live_ prefix (Authorization: Bearer bz_live_...)'\n  description: Scoped API key created in the API keys dashboard; keep it on your server only; credits are drawn from the workspace that owns the key.\n- name: oauth2\n  type: oauth2\n  surface: MCP (https://bezora.io/api/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://bezora.io/oauth/authorize\n      tokenUrl: https://bezora.io/oauth/token\n      pkce: S256\n  registration_endpoint: https://bezora.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - ads:read\n\
  \  - ads:write\n  - billing:read\n  description: Claude.ai custom connectors and ChatGPT developer mode sign in through OAuth instead of a copied key (authorization server metadata published at /.well-known/oauth-authorization-server).\n"
source_yaml_url: https://artifacts.apis.io/bezora-io/authentication/bezora-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- Advertising
- MCP
- Creative Tools
---
