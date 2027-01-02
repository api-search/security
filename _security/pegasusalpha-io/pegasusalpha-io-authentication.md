---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pegasus Alpha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pegasus Alpha declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pegasus Alpha
provider_slug: pegasusalpha-io
scheme_count: 2
schemes:
- applies_to: https://pegasus-mcp.vercel.app/mcp
  dynamic_client_registration: https://pegasus-mcp.vercel.app/register
  evidence: https://pegasus-mcp.vercel.app/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://pegasus-mcp.vercel.app/authorize
      scopes:
        mcp: Access to the read-only research connector
      tokenUrl: https://pegasus-mcp.vercel.app/token
  name: mcp-oauth
  pkce: S256
  type: oauth2
- applies_to: https://pegasus-mcp.vercel.app/mcp
  evidence: https://www.pegasusalpha.io/agents
  header: Authorization
  key_prefix: pgk_
  name: firm-key-bearer
  quote: 'Tools that cannot open a sign-in page can still send the key as a bearer token ( Authorization: Bearer pgk_... ).'
  scheme: bearer
  type: http
slug: pegasusalpha-io-authentication
source_filename: pegasusalpha-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.pegasusalpha.io/agents\ndocs: https://www.pegasusalpha.io/agents\nsummary: Access is by firm key (prefix pgk_), one key per firm, issued on request. The remote MCP connector signs in through an OAuth sign-in page where the firm key is pasted once (session lasts 30 days), or accepts the key directly as a bearer token.\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://pegasus-mcp.vercel.app/authorize\n      tokenUrl: https://pegasus-mcp.vercel.app/token\n      scopes:\n        mcp: Access to the read-only research connector\n  pkce: S256\n  dynamic_client_registration: https://pegasus-mcp.vercel.app/register\n  evidence: https://pegasus-mcp.vercel.app/.well-known/oauth-authorization-server\n  applies_to: https://pegasus-mcp.vercel.app/mcp\n- name: firm-key-bearer\n  type: http\n  scheme: bearer\n  key_prefix: pgk_\n  header: Authorization\n  quote: 'Tools\
  \ that cannot open a sign-in page can still send the key as a bearer token ( Authorization: Bearer pgk_... ).'\n  evidence: https://www.pegasusalpha.io/agents\n  applies_to: https://pegasus-mcp.vercel.app/mcp\n"
source_yaml_url: https://artifacts.apis.io/pegasusalpha-io/authentication/pegasusalpha-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Equity Research
- Financial Data
- Artificial Intelligence
- MCP
- Investment Research
- Stocks
---
