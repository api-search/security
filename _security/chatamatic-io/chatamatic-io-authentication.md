---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chatamatic-io-openapi-generated.yml
  format: yaml
  label: Chatamatic API
  slug: chatamatic-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatamatic-io/openapi/_ae-authored/chatamatic-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Chatamatic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chatamatic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Chatamatic
provider_slug: chatamatic-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  header: Authorization
  in: header
  key_prefix: cmk_
  name: bearer
  note: '"A key starts with `cmk_`." Created by owners and admins under Settings > API keys & agents; a key can never do more than the person who created it.'
  scheme: bearer
  source: https://chatamatic.io/docs/api/
  type: http
- applies_to:
  - MCP server
  dynamic_client_registration: https://app.chatamatic.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.chatamatic.io/oauth/authorize
      refreshUrl: https://app.chatamatic.io/oauth/token
      scopes:
      - mcp:use
      - campaigns:read
      - campaigns:write
      - leads:read
      - leads:write
      - analytics:read
      - channels:read
      tokenUrl: https://app.chatamatic.io/oauth/token
  name: oauth2
  note: Claude and ChatGPT only connect by signing in and do not accept a pasted API key.
  pkce: S256
  source: https://app.chatamatic.io/.well-known/oauth-authorization-server
  type: oauth2
slug: chatamatic-io-authentication
source_filename: chatamatic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://chatamatic.io/docs/api/\n- https://chatamatic.io/docs/ai-assistants/\n- https://app.chatamatic.io/.well-known/oauth-authorization-server\n- https://mcp.chatamatic.io/.well-known/oauth-protected-resource\ndocs: https://chatamatic.io/docs/api/\nsummary: 'REST API: workspace-scoped API key sent as Authorization: Bearer (keys start with cmk_, shown once, rotatable and revocable, one workspace each). MCP server: OAuth 2.1 authorization code + PKCE (S256) with dynamic client registration against app.chatamatic.io, or the same API key as a Bearer header.'\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: cmk_\n  applies_to:\n  - REST API\n  - MCP server\n  note: '\"A key starts with `cmk_`.\" Created by owners and admins under Settings > API keys & agents; a key can never do more than the person who created it.'\n  source: https://chatamatic.io/docs/api/\n- name:\
  \ oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.chatamatic.io/oauth/authorize\n      tokenUrl: https://app.chatamatic.io/oauth/token\n      refreshUrl: https://app.chatamatic.io/oauth/token\n      scopes:\n      - mcp:use\n      - campaigns:read\n      - campaigns:write\n      - leads:read\n      - leads:write\n      - analytics:read\n      - channels:read\n  pkce: S256\n  dynamic_client_registration: https://app.chatamatic.io/oauth/register\n  applies_to:\n  - MCP server\n  note: Claude and ChatGPT only connect by signing in and do not accept a pasted API key.\n  source: https://app.chatamatic.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/chatamatic-io/authentication/chatamatic-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Marketing Automation
- Instagram
- Messaging
- Lead Generation
- MCP
- Chatbots
---
