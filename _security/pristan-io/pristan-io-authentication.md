---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pristan-io-openapi-generated.yml
  format: yaml
  label: Pristan API
  slug: pristan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pristan-io/openapi/_ae-authored/pristan-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pristan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pristan declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Pristan
provider_slug: pristan-io
scheme_count: 4
schemes:
- api: Pristan API v1
  availability: Agency 30 and Platform plans
  evidence: Authentication Agency 30 and Platform plans. Keys start with pk_live_ or pk_test_.
  header: Authorization
  in: header
  key_prefixes:
  - pk_live_
  - pk_test_
  name: bearerKey
  scheme: bearer
  type: http
- api: Pristan MCP Server (https://pristan.io/mcp/account)
  dynamic_client_registration: https://pristan.io/oauth/register
  evidence: https://pristan.io/.well-known/oauth-authorization-server (HTTP 200)
  flows:
    authorizationCode:
      authorizationUrl: https://pristan.io/oauth/authorize
      scopes:
        mcp:use: Use the Pristan MCP server on behalf of the signed-in person
      tokenUrl: https://pristan.io/oauth/token
  name: mcpOAuth
  pkce: S256
  type: oauth2
- api: Pristan MCP Server (https://pristan.io/mcp)
  evidence: Without an account Check a website, get a preview with a claim link, see plans and web address ideas. https://pristan.io/mcp
  name: mcpAnonymous
  type: none
- api: Pristan MCP Server
  availability: Pro and agency plans
  evidence: Pro and agency plans can also make a personal token on the account page, under Connected assistants, for tools that cannot sign in.
  name: personalToken
  scheme: bearer
  type: http
slug: pristan-io-authentication
source_filename: pristan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pristan.io/developers#authentication\ndocs: https://pristan.io/developers#authentication\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  api: Pristan API v1\n  key_prefixes:\n  - pk_live_\n  - pk_test_\n  availability: Agency 30 and Platform plans\n  evidence: Authentication Agency 30 and Platform plans. Keys start with pk_live_ or pk_test_.\n- name: mcpOAuth\n  type: oauth2\n  api: Pristan MCP Server (https://pristan.io/mcp/account)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://pristan.io/oauth/authorize\n      tokenUrl: https://pristan.io/oauth/token\n      scopes:\n        mcp:use: Use the Pristan MCP server on behalf of the signed-in person\n  pkce: S256\n  dynamic_client_registration: https://pristan.io/oauth/register\n  evidence: https://pristan.io/.well-known/oauth-authorization-server (HTTP 200)\n- name: mcpAnonymous\n  type: none\n\
  \  api: Pristan MCP Server (https://pristan.io/mcp)\n  evidence: Without an account Check a website, get a preview with a claim link, see plans and web address ideas. https://pristan.io/mcp\n- name: personalToken\n  type: http\n  scheme: bearer\n  api: Pristan MCP Server\n  availability: Pro and agency plans\n  evidence: Pro and agency plans can also make a personal token on the account page, under Connected assistants, for tools that cannot sign in.\n"
source_yaml_url: https://artifacts.apis.io/pristan-io/authentication/pristan-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Website Hosting
- Website Compliance
- AI Website Builder
- MCP
- Privacy
- Cookies
- Accessibility
- Web Publishing
---
