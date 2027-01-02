---
anonymous_access: false
api_key_in: []
api_specs:
- filename: post-relay-io-public-api-openapi.yml
  format: yaml
  label: PostRelay Public API
  slug: post-relay-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-relay-io/openapi/post-relay-io-public-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PostRelay Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostRelay secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PostRelay
provider_slug: post-relay-io
scheme_count: 2
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/post-relay-io-openapi.yml
  type: http
- authorization_url: https://post-relay.io/oauth/authorize
  flows:
  - authorization_code
  lifetimes: Access tokens last one hour. Refresh tokens rotate on every use and expire 30 days after issuance; reusing a rotated token revokes its family.
  name: oauth2
  pkce: S256
  registration_url: https://post-relay.io/api/public/oauth/register
  revocation_url: https://post-relay.io/api/public/oauth/revoke
  scopes: scopes/post-relay-io-scopes.yml
  sources:
  - https://post-relay.io/.well-known/oauth-authorization-server
  - https://post-relay.io/docs/mcp
  token_endpoint_auth_methods:
  - none
  token_url: https://post-relay.io/api/public/oauth/token
  type: oauth2
slug: post-relay-io-authentication
source_filename: post-relay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/post-relay-io-openapi.yml\n- https://post-relay.io/docs/mcp\n- https://post-relay.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/post-relay-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://post-relay.io/oauth/authorize\n  token_url: https://post-relay.io/api/public/oauth/token\n  registration_url: https://post-relay.io/api/public/oauth/register\n  revocation_url: https://post-relay.io/api/public/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  scopes: scopes/post-relay-io-scopes.yml\n  lifetimes: Access tokens last one hour. Refresh tokens rotate on every use and expire 30 days after issuance; reusing a rotated token revokes its family.\n  sources:\n  - https://post-relay.io/.well-known/oauth-authorization-server\n\
  \  - https://post-relay.io/docs/mcp\ndocs: https://post-relay.io/docs/mcp\napi_keys:\n  text: send a scoped PostRelay API key\n  header: 'Authorization: Bearer <PostRelay API key>'\n  created_in: Agents\n  limits: 'Active API keys: Free 1, up to 90 days each; Personal 5, up to 180 days each; Business 20, up to 365 days each'\n  source: https://post-relay.io/docs/limits\n"
source_yaml_url: https://artifacts.apis.io/post-relay-io/authentication/post-relay-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Social Media
- Publishing
- Scheduling
- MCP
- AI Agents
- Video
- Content Distribution
---
