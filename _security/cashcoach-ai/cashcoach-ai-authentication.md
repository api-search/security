---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CashCoach Authentication
name_suffix: Authentication
oauth_flows: []
overview: CashCoach declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CashCoach
provider_slug: cashcoach-ai
scheme_count: 2
schemes:
- applies_to: https://mcp.cashcoach.ai/mcp
  discovery:
  - status: 200
    url: https://mcp.cashcoach.ai/.well-known/oauth-protected-resource/mcp
  - status: 200
    url: https://mcp.cashcoach.ai/.well-known/oauth-authorization-server
  docs_quote: Choose OAuth if your app asks, and leave the client ID and client secret blank unless a step below says otherwise.
  dynamic_client_registration: https://mcp.cashcoach.ai/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.cashcoach.ai/authorize
      refreshUrl: https://mcp.cashcoach.ai/token
      scopes:
      - transactions:read
      - spending:read
      - goals:read
      - accounts:read
      - recurring:read
      - categories:read
      tokenUrl: https://mcp.cashcoach.ai/token
  grant_types:
  - authorization_code
  - refresh_token
  name: cashcoach-mcp-oauth
  note: Endpoint values read from the published discovery documents (GET only); the authorize/token/register/revoke endpoints were not called.
  pkce: S256
  revocation_endpoint: https://mcp.cashcoach.ai/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://tools-mcp.cashcoach.ai/mcp
  docs: https://docs.cashcoach.ai/tools/
  docs_quote: There is no sign-in and no API key.
  name: cashcoach-tools-anonymous
  type: none
slug: cashcoach-ai-authentication
source_filename: cashcoach-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.cashcoach.ai/connect-your-ai\ndocs: https://docs.cashcoach.ai/ai/mcp/\nsummary: CashCoach publishes no REST API. Its two surfaces are MCP servers. The account server (mcp.cashcoach.ai/mcp) uses OAuth 2.0 authorization code with PKCE, discovered through RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata. The calculators server (tools-mcp.cashcoach.ai/mcp) is anonymous (\"There is no sign-in and no API key\").\nschemes:\n- name: cashcoach-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.cashcoach.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.cashcoach.ai/authorize\n      tokenUrl: https://mcp.cashcoach.ai/token\n      refreshUrl: https://mcp.cashcoach.ai/token\n      scopes: [transactions:read, spending:read, goals:read, accounts:read, recurring:read, categories:read]\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code,\
  \ refresh_token]\n  dynamic_client_registration: https://mcp.cashcoach.ai/register\n  revocation_endpoint: https://mcp.cashcoach.ai/revoke\n  discovery:\n  - url: https://mcp.cashcoach.ai/.well-known/oauth-protected-resource/mcp\n    status: 200\n  - url: https://mcp.cashcoach.ai/.well-known/oauth-authorization-server\n    status: 200\n  docs_quote: \"Choose OAuth if your app asks, and leave the client ID and client secret blank unless a step below says otherwise.\"\n  note: Endpoint values read from the published discovery documents (GET only); the authorize/token/register/revoke endpoints were not called.\n- name: cashcoach-tools-anonymous\n  type: none\n  applies_to: https://tools-mcp.cashcoach.ai/mcp\n  docs: https://docs.cashcoach.ai/tools/\n  docs_quote: \"There is no sign-in and no API key.\"\n"
source_yaml_url: https://artifacts.apis.io/cashcoach-ai/authentication/cashcoach-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Personal Finance
- Budgeting
- Artificial Intelligence
- MCP
- Fintech
- Consumer
---
