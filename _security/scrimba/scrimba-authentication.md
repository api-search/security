---
anonymous_access: true
api_key_in: []
api_specs:
- filename: scrimba-openapi-generated.yml
  format: yaml
  label: Scrimba Explain API
  slug: scrimba-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrimba/openapi/_ae-authored/scrimba-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scrimba Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scrimba declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Scrimba
provider_slug: scrimba
scheme_count: 3
schemes:
- applies_to: Explain REST API (https://scrimba.com/api/v1)
  guidance: Keep the key on your server, never in a browser or an app you ship.
  key_prefix: scr_live_
  max_keys: 20
  name: bearer
  obtain: Sign in to scrimba.com, open settings, API keys section, Create API key; shown once.
  probed:
    body_code: unauthorized
    status: 401
    url: https://scrimba.com/api/v1/explainers
  revocation: Revoke next to the key; requests with a revoked key return 401.
  scheme: bearer
  type: http
- applies_to: Explain MCP servers https://scrimba.com/explain/mcp and https://scrimba.com/explain/pr/mcp
  name: none
  note: '"Explain has no sign-in step" and "takes no API key"; anonymous tools/list returned 200. Ownership is established by signing in through the claim link.'
  type: none
- applies_to: MCP clients that negotiate OAuth with scrimba.com
  dynamic_registration: https://scrimba.com/auth/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://scrimba.com/auth/mcp/authorize
      scopes:
        explain:edit: as advertised in scopes_supported
      tokenUrl: https://scrimba.com/auth/mcp/token
  name: mcp-oauth
  pkce: S256
  source: https://scrimba.com/.well-known/oauth-authorization-server
  type: oauth2
slug: scrimba-authentication
source_filename: scrimba-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Scrimba authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.scrimba.com/explain/api\ndocs: https://docs.scrimba.com/explain/api#api-keys\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: Explain REST API (https://scrimba.com/api/v1)\n  key_prefix: scr_live_\n  obtain: Sign in to scrimba.com, open settings, API keys section, Create API key; shown once.\n  revocation: Revoke next to the key; requests with a revoked key return 401.\n  max_keys: 20\n  guidance: Keep the key on your server, never in a browser or an app you ship.\n  probed:\n    url: https://scrimba.com/api/v1/explainers\n    status: 401\n    body_code: unauthorized\n- name: none\n  type: none\n  applies_to: Explain MCP servers https://scrimba.com/explain/mcp and https://scrimba.com/explain/pr/mcp\n  note: '\"Explain has no sign-in step\" and \"takes no API key\"; anonymous tools/list returned 200. Ownership is established by signing in through the claim link.'\n\
  - name: mcp-oauth\n  type: oauth2\n  applies_to: MCP clients that negotiate OAuth with scrimba.com\n  flows:\n    authorizationCode:\n      authorizationUrl: https://scrimba.com/auth/mcp/authorize\n      tokenUrl: https://scrimba.com/auth/mcp/token\n      scopes:\n        explain:edit: as advertised in scopes_supported\n  pkce: S256\n  dynamic_registration: https://scrimba.com/auth/mcp/register\n  source: https://scrimba.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/scrimba/authentication/scrimba-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Education
- Learning
- Coding Courses
- Video
- Artificial Intelligence
- Explainers
- MCP
- Developer Tools
---
