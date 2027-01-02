---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Redbird Authentication
name_suffix: Authentication
oauth_flows: []
overview: Redbird declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Redbird
provider_slug: redbird
scheme_count: 2
schemes:
- api: Redbird REST API
  format: Token <token>
  header: Authorization
  in: header
  name: TokenAuth
  note: 'Docs: tokens only need to be retrieved once at the start of execution and can be re-used for each subsequent API call. Not exercised by us (no calls to auth endpoints).'
  obtain: 'POST https://app.redbird.io/api/api_token_auth with an existing Redbird username and password returns {"token": ...}'
  type: apiKey
- api: Redbird MCP Server
  bearer_methods:
  - header
  dynamic_client_registration: https://mcp.redbird.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.redbird.io/oauth/authorize
      refreshUrl: https://mcp.redbird.io/oauth/token
      scopes:
        redbird:mcp: Access to the Redbird MCP server
      tokenUrl: https://mcp.redbird.io/oauth/token
  name: RedbirdMcpOAuth
  note: 'Read from the anonymously served RFC 9728 protected-resource and RFC 8414 authorization-server metadata. Docs: sign-in renews automatically; after about a month unused the user must sign in and Approve again.'
  pkce: S256
  revocation_endpoint: https://mcp.redbird.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
slug: redbird-authentication
source_filename: redbird-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.redbird.io/docs/api-tutorial\n- https://docs.redbird.io/docs/activating-redbird-in-claude\n- https://mcp.redbird.io/.well-known/oauth-authorization-server\n- https://mcp.redbird.io/.well-known/oauth-protected-resource\ndocs: https://docs.redbird.io/docs/api-tutorial\nschemes:\n- name: TokenAuth\n  api: Redbird REST API\n  type: apiKey\n  in: header\n  header: Authorization\n  format: Token <token>\n  obtain: 'POST https://app.redbird.io/api/api_token_auth with an existing Redbird username and password returns {\"token\": ...}'\n  note: 'Docs: tokens only need to be retrieved once at the start of execution and can be re-used for each subsequent API call. Not exercised by us (no calls to auth endpoints).'\n- name: RedbirdMcpOAuth\n  api: Redbird MCP Server\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.redbird.io/oauth/authorize\n      tokenUrl: https://mcp.redbird.io/oauth/token\n\
  \      refreshUrl: https://mcp.redbird.io/oauth/token\n      scopes:\n        redbird:mcp: Access to the Redbird MCP server\n  pkce: S256\n  dynamic_client_registration: https://mcp.redbird.io/oauth/register\n  revocation_endpoint: https://mcp.redbird.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  bearer_methods:\n  - header\n  note: 'Read from the anonymously served RFC 9728 protected-resource and RFC 8414 authorization-server metadata. Docs: sign-in renews automatically; after about a month unused the user must sign in and\n    Approve again.'\nmfa:\n  documented: true\n  docs: https://docs.redbird.io/docs/setting-up-multi-factor-authentication-credentials\n"
source_yaml_url: https://artifacts.apis.io/redbird/authentication/redbird-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Workflow Automation
- Analytics
- Data Integration
- Reporting
- MCP
- AI Agents
---
