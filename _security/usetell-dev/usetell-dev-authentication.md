---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usetell-dev-openapi-generated.yml
  format: yaml
  label: Tell REST API
  slug: tell-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetell-dev/openapi/_ae-authored/usetell-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tell Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tell declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tell
provider_slug: usetell-dev
scheme_count: 2
schemes:
- applies_to: REST API https://usetell.dev/api/v1
  key_prefix: tell_live_
  name: bearer
  scheme: bearer
  storage: API keys are stored only as SHA-256 hashes (privacy policy)
  type: http
  where_created: Create keys in the app.
- applies_to: MCP server https://usetell.dev/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://usetell.dev/oauth/authorize
      scopes:
        tell: Access to the Tell workspace
      tokenUrl: https://usetell.dev/oauth/token
  metadata: https://usetell.dev/.well-known/oauth-authorization-server
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://usetell.dev/oauth/register
  revocation_endpoint: https://usetell.dev/oauth/revoke
  token_endpoint_auth_methods:
  - none
  token_lifetime: access tokens expire after an hour and refresh tokens after 60 days
  type: oauth2
slug: usetell-dev-authentication
source_filename: usetell-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://usetell.dev/docs\n- https://usetell.dev/.well-known/oauth-authorization-server\ndocs: https://usetell.dev/docs\nsummary: 'REST API uses a bearer API key (Authorization: Bearer tell_live_...) created in the app; the MCP server uses OAuth 2.1 authorization code with PKCE against usetell.dev.'\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: REST API https://usetell.dev/api/v1\n  key_prefix: tell_live_\n  where_created: Create keys in the app.\n  storage: API keys are stored only as SHA-256 hashes (privacy policy)\n- name: oauth2\n  type: oauth2\n  applies_to: MCP server https://usetell.dev/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://usetell.dev/oauth/authorize\n      tokenUrl: https://usetell.dev/oauth/token\n      scopes:\n        tell: Access to the Tell workspace\n  pkce:\n  - S256\n  registration_endpoint: https://usetell.dev/oauth/register\n  revocation_endpoint:\
  \ https://usetell.dev/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  token_lifetime: access tokens expire after an hour and refresh tokens after 60 days\n  metadata: https://usetell.dev/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/usetell-dev/authentication/usetell-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Lead Enrichment
- Email Verification
- Sales
- Cold Email
- Buying Signals
- MCP
- Outreach
---
