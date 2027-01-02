---
anonymous_access: false
api_key_in: []
api_specs:
- filename: propform-io-openapi-generated.yml
  format: yaml
  label: propform REST API
  slug: propform-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propform-io/openapi/_ae-authored/propform-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: propform Authentication
name_suffix: Authentication
oauth_flows: []
overview: propform declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: propform
provider_slug: propform-io
scheme_count: 2
schemes:
- failure: 401 when no key or an invalid key is provided
  header: 'Authorization: Bearer pf_live_…'
  issued: Settings → API Keys (shown once)
  key_prefix: pf_live_
  limits: A maximum of 10 API keys are permitted per account.
  name: apiKeyBearer
  revocation: A revoked key loses access immediately.
  scheme: bearer
  scoping: 'per-key areas: propform features (default) and onOffice data (only when activated by propform); missing area -> 403 api_key_area_missing'
  surface: REST API https://propform.io/api/v1
  type: http
- flows:
    authorizationCode:
      authorizationUrl: https://propform.io/oauth/authorize
      pkce: S256
      refresh: true
      tokenUrl: https://propform.io/oauth/token
  name: mcpOAuth
  registration_endpoint: https://propform.io/oauth/register
  scopes:
  - forms:read
  - forms:write
  - submissions:read
  - staff:manage
  - offline_access
  surface: MCP server https://propform.io/mcp
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: propform-io-authentication
source_filename: propform-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://propform.io/en/docs/referenz/api\n- https://propform.io/en/docs/referenz/mcp\n- https://propform.io/.well-known/oauth-authorization-server\ndocs: https://propform.io/en/docs/referenz/api\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  surface: REST API https://propform.io/api/v1\n  header: 'Authorization: Bearer pf_live_…'\n  key_prefix: pf_live_\n  issued: Settings → API Keys (shown once)\n  limits: A maximum of 10 API keys are permitted per account.\n  scoping: 'per-key areas: propform features (default) and onOffice data (only when activated by propform); missing area -> 403 api_key_area_missing'\n  revocation: A revoked key loses access immediately.\n  failure: 401 when no key or an invalid key is provided\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server https://propform.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://propform.io/oauth/authorize\n      tokenUrl:\
  \ https://propform.io/oauth/token\n      pkce: S256\n      refresh: true\n  registration_endpoint: https://propform.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - forms:read\n  - forms:write\n  - submissions:read\n  - staff:manage\n  - offline_access\nsummary: REST uses account API keys (pf_live_) as bearer tokens with per-key areas; the MCP server uses OAuth 2.1 authorization code with PKCE and dynamic client registration, no API key.\n"
source_yaml_url: https://artifacts.apis.io/propform-io/authentication/propform-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Forms
- Real Estate
- On Office
- CRM
- PDF
- E-Signature
- MCP
- Webhook
- Germany
---
