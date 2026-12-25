---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Yarn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yarn declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Yarn
provider_slug: yarn-so
scheme_count: 2
schemes:
- api: Yarn Labs API
  header: 'Authorization: Bearer yl_123_...'
  in: header
  key_prefixes:
  - yl_
  - qb_ (keys from quebec.yarn.so also accepted)
  name: yarnLabsBearer
  provisioning: '"curl -X POST https://labs.yarn.so/keys" returns 201 {"api_key": "yl_123_...", ...}. "There is no signup. We only show the key once, so save it."'
  recovery: If you lose it, email help@yarn.so from the address you verified or paid with and we'll move the balance to a new key.
  scheme: bearer
  source: https://labs.yarn.so/
  type: http
- api: Yarn MCP Server
  authorization_servers:
  - https://mcp.yarn.so
  bearer_methods_supported:
  - header
  endpoint: https://mcp.yarn.so/mcp
  name: yarnMcpOAuth
  protected_resource_metadata: https://mcp.yarn.so/.well-known/oauth-protected-resource/mcp
  scopes_supported:
  - yarn
  source: https://docs.yarn.so/mcp/connect
  type: oauth2
  user_sign_in: Continue with Google, or Company SSO (work email), then pick a workspace and Approve.
  verified: probed (GET of the protected-resource metadata returned 200 on 2026-12-24)
slug: yarn-so-authentication
source_filename: yarn-so-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://labs.yarn.so/\ndocs: https://labs.yarn.so/\nnote: No OpenAPI is published, so nothing was derived from a contract. Two surfaces, read from the docs and the MCP server's protected-resource metadata.\nschemes:\n- name: yarnLabsBearer\n  api: Yarn Labs API\n  type: http\n  scheme: bearer\n  in: header\n  header: 'Authorization: Bearer yl_123_...'\n  key_prefixes: ['yl_', 'qb_ (keys from quebec.yarn.so also accepted)']\n  provisioning: '\"curl -X POST https://labs.yarn.so/keys\" returns 201 {\"api_key\": \"yl_123_...\", ...}. \"There is no signup. We only show the key once, so save it.\"'\n  recovery: \"If you lose it, email help@yarn.so from the address you verified or paid with and we'll move the balance to a new key.\"\n  source: https://labs.yarn.so/\n- name: yarnMcpOAuth\n  api: Yarn MCP Server\n  type: oauth2\n  endpoint: https://mcp.yarn.so/mcp\n  protected_resource_metadata: https://mcp.yarn.so/.well-known/oauth-protected-resource/mcp\n\
  \  authorization_servers: ['https://mcp.yarn.so']\n  bearer_methods_supported: [header]\n  scopes_supported: [yarn]\n  user_sign_in: Continue with Google, or Company SSO (work email), then pick a workspace and Approve.\n  source: https://docs.yarn.so/mcp/connect\n  verified: probed (GET of the protected-resource metadata returned 200 on 2026-12-24)\n"
source_yaml_url: https://artifacts.apis.io/yarn-so/authentication/yarn-so-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Video
- Video Generation
- Product Demos
- Go-To-Market
- Sales Enablement
- MCP
- Generative AI
---
