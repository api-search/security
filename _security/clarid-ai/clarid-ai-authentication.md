---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Clarid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clarid declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Clarid
provider_slug: clarid-ai
scheme_count: 2
schemes:
- description: For server-to-server integrations and CLI tools. Pass your API key in the Authorization header.
  header: Authorization
  in: header
  key_prefix: sk_clarid_
  name: apiKeyBearer
  scheme: bearer
  source: https://www.clarid.ai/docs/mcp
  type: http
- dynamic_client_registration: RFC 7591
  flows:
    authorizationCode:
      authorizationUrl: https://api.clarid.ai/oauth/authorize
      registrationUrl: https://api.clarid.ai/oauth/register
      revocationUrl: https://api.clarid.ai/oauth/revoke
      scopes:
        compliance:read: Read compliance data (scope name as advertised; no description published)
        compliance:write: Write compliance data (scope name as advertised; no description published)
      tokenUrl: https://api.clarid.ai/oauth/token
  name: oauth2
  pkce: S256
  source: https://api.clarid.ai/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  type: oauth2
slug: clarid-ai-authentication
source_filename: clarid-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.clarid.ai/docs/mcp\n- https://api.clarid.ai/.well-known/oauth-authorization-server\n- https://www.clarid.ai/security\ndocs: https://www.clarid.ai/docs/mcp\nsummary: The Clarid MCP server accepts a Bearer API key (generated under Settings > Integrations, prefixed sk_clarid_) for server-to-server use, or OAuth 2.0 authorization code with PKCE (S256) and Dynamic Client Registration for interactive AI-assistant use.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: sk_clarid_\n  description: For server-to-server integrations and CLI tools. Pass your API key in the Authorization header.\n  source: https://www.clarid.ai/docs/mcp\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.clarid.ai/oauth/authorize\n      tokenUrl: https://api.clarid.ai/oauth/token\n      revocationUrl: https://api.clarid.ai/oauth/revoke\n\
  \      registrationUrl: https://api.clarid.ai/oauth/register\n      scopes:\n        compliance:read: Read compliance data (scope name as advertised; no description published)\n        compliance:write: Write compliance data (scope name as advertised; no description published)\n  pkce: S256\n  dynamic_client_registration: RFC 7591\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - none\n  source: https://api.clarid.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/clarid-ai/authentication/clarid-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Compliance
- Banking
- RegTech
- HMDA
- Fair Lending
- MCP
- Credit Union
---
