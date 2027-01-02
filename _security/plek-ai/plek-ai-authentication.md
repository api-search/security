---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Plek Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plek declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Plek
provider_slug: plek-ai
scheme_count: 1
schemes:
- applies_to: https://mcp.plek.ai/mcp
  authorization_url: https://app.plek.ai/oauth/mcp/bridge/authorize/
  bearer_methods:
  - header
  client_auth:
  - none
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.plek.ai/
  name: plek-mcp-oauth
  pkce:
  - S256
  registration_url: https://app.plek.ai/oauth/mcp/bridge/register/
  revocation_url: https://app.plek.ai/oauth/mcp/bridge/revoke/
  scopes:
  - https://mcp.plek.ai/mcp/read
  token_url: https://app.plek.ai/oauth/mcp/bridge/token/
  type: oauth2
slug: plek-ai-authentication
source_filename: plek-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://app.plek.ai/.well-known/oauth-authorization-server\n- https://mcp.plek.ai/.well-known/oauth-protected-resource/mcp\nsummary: 'The Plek MCP server is protected by OAuth 2.0 authorization code with PKCE (S256) issued by app.plek.ai, with public clients (token_endpoint_auth_methods_supported: none), dynamic client registration\n  and refresh tokens; bearer tokens go in the Authorization header. The Plek web app signs users in with one-time email codes rather than passwords.'\nschemes:\n- name: plek-mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://app.plek.ai/\n  authorization_url: https://app.plek.ai/oauth/mcp/bridge/authorize/\n  token_url: https://app.plek.ai/oauth/mcp/bridge/token/\n  revocation_url: https://app.plek.ai/oauth/mcp/bridge/revoke/\n  registration_url: https://app.plek.ai/oauth/mcp/bridge/register/\n  pkce:\n  - S256\n  client_auth:\n  - none\n  grant_types:\n  - authorization_code\n\
  \  - refresh_token\n  bearer_methods:\n  - header\n  scopes:\n  - https://mcp.plek.ai/mcp/read\n  applies_to: https://mcp.plek.ai/mcp\ndocs: https://plek.ai/#faq\nnote: Endpoints are recorded from metadata only; the authorize/token/register endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/plek-ai/authentication/plek-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Private Equity
- Workforce Analytics
- Organizational Design
- Artificial Intelligence
- Compensation Benchmarking
---
