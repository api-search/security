---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FlowContent Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlowContent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FlowContent
provider_slug: flowcontent-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  description: FlowContent uses OAuth 2.0 with Dynamic Client Registration (DCR) and PKCE. When you connect via mcp-remote, you'll be redirected to FlowContent's login page. After authentication, a token is issued and used for all subsequent tool calls.
  flows:
    authorizationCode:
      authorizationUrl: https://flowbackendapi.store/api/oauth/authorize
      refreshUrl: https://flowbackendapi.store/api/oauth/token
      scopes:
        flowcontent: Single scope advertised in scopes_supported
      tokenUrl: https://flowbackendapi.store/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://flowbackendapi.store
  name: oauth2
  pkce: S256
  protected_resource: https://api.flowcontent.io/api/mcp
  registration_endpoint: https://flowbackendapi.store/api/oauth/register
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
slug: flowcontent-io-authentication
source_filename: flowcontent-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://flowbackendapi.store/docs\n- https://api.flowcontent.io/.well-known/oauth-protected-resource\n- https://flowbackendapi.store/.well-known/oauth-authorization-server\ndocs: https://flowbackendapi.store/docs\nschemes:\n- name: oauth2\n  type: oauth2\n  description: \"FlowContent uses OAuth 2.0 with Dynamic Client Registration (DCR) and PKCE. When you connect via mcp-remote, you'll be redirected to FlowContent's login page. After authentication, a token is issued and used for all subsequent tool calls.\"\n  flows:\n    authorizationCode:\n      authorizationUrl: https://flowbackendapi.store/api/oauth/authorize\n      tokenUrl: https://flowbackendapi.store/api/oauth/token\n      refreshUrl: https://flowbackendapi.store/api/oauth/token\n      scopes:\n        flowcontent: Single scope advertised in scopes_supported\n  registration_endpoint: https://flowbackendapi.store/api/oauth/register\n  pkce: S256\n  grant_types: [authorization_code,\
  \ refresh_token]\n  token_endpoint_auth_methods: [none, client_secret_post]\n  bearer_methods: [header]\n  issuer: https://flowbackendapi.store\n  protected_resource: https://api.flowcontent.io/api/mcp\nnote: Endpoint values are read from the published OAuth protected-resource and authorization-server metadata (RFC 9728 / RFC 8414). The fc_-prefixed API token mentioned in apis.yml is not described on the published MCP docs page. No authentication endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/flowcontent-io/authentication/flowcontent-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- Content Creation
- Social Media
- AI Agents
- Video
- MCP
---
