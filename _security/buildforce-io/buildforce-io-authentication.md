---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wrenk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wrenk declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wrenk
provider_slug: buildforce-io
scheme_count: 1
schemes:
- applies_to: https://mcp.buildforce.io/mcp
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  description: 'OAuth 2.1 + PKCE (docs: "Authorization: OAuth 2.1 + PKCE"). Authorization code grant with S256 PKCE, public clients (token_endpoint_auth_methods_supported: none), dynamic client registration.'
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.buildforce.io/authorize
      refreshUrl: https://mcp.buildforce.io/token
      scopes:
      - mcp.read
      - mcp.write
      - offline_access
      tokenUrl: https://mcp.buildforce.io/token
  issuer: https://mcp.buildforce.io
  name: oauth2
  registration_endpoint: https://mcp.buildforce.io/register
  type: oauth2
slug: buildforce-io-authentication
source_filename: buildforce-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.wrenk.ai/docs/mcp\n- https://mcp.buildforce.io/.well-known/oauth-authorization-server\ndocs: https://www.wrenk.ai/docs/mcp\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.buildforce.io/mcp\n  description: 'OAuth 2.1 + PKCE (docs: \"Authorization: OAuth 2.1 + PKCE\"). Authorization code grant with S256 PKCE, public clients (token_endpoint_auth_methods_supported: none), dynamic client registration.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.buildforce.io/authorize\n      tokenUrl: https://mcp.buildforce.io/token\n      refreshUrl: https://mcp.buildforce.io/token\n      scopes: [mcp.read, mcp.write, offline_access]\n  registration_endpoint: https://mcp.buildforce.io/register\n  code_challenge_methods: [S256]\n  bearer_methods: [header]\n  issuer: https://mcp.buildforce.io\nnotes: The connector signs in to an existing Wrenk account; accounts are created in the browser\
  \ at https://www.wrenk.ai/auth. Tokens are stated to be encrypted at rest with per-tenant scoping enforced at the gateway.\n"
source_yaml_url: https://artifacts.apis.io/buildforce-io/authentication/buildforce-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Salesforce
- HubSpot
- ServiceNow
- MCP
- AI Agents
- Health Checks
- DevOps
- Configuration Management
---
