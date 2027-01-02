---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Markloop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Markloop declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Markloop
provider_slug: markloop-io
scheme_count: 1
schemes:
- authorizationUrl: https://app.markloop.io/api/auth/mcp/authorize
  bearer_methods:
  - header
  consent: 'When you approve, you pick the workspace and the scope: all projects you can edit, or only the projects you select.'
  evidence: https://markloop.io/docs/data-security
  flow: authorizationCode
  metadata:
  - https://app.markloop.io/.well-known/oauth-authorization-server
  - https://app.markloop.io/.well-known/oauth-protected-resource
  name: oauth2
  pkce: S256
  refresh: true
  registrationUrl: https://app.markloop.io/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  tokenUrl: https://app.markloop.io/api/auth/mcp/token
  type: oauth2
slug: markloop-io-authentication
source_filename: markloop-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://markloop.io/docs/connect\ndocs: https://markloop.io/docs/data-security\nsummary: The only programmatic surface is the remote MCP server, and it authenticates with OAuth 2.0 in the browser; Markloop documents that there is no API key.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://app.markloop.io/api/auth/mcp/authorize\n  tokenUrl: https://app.markloop.io/api/auth/mcp/token\n  registrationUrl: https://app.markloop.io/api/auth/mcp/register\n  refresh: true\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  bearer_methods:\n  - header\n  metadata:\n  - https://app.markloop.io/.well-known/oauth-authorization-server\n  - https://app.markloop.io/.well-known/oauth-protected-resource\n  consent: 'When you approve, you pick the workspace and the scope: all projects you can edit, or only the projects you select.'\n  evidence: https://markloop.io/docs/data-security\n\
  api_keys:\n  supported: false\n  evidence: 'Sign-in: in your browser (OAuth). There is no API key.'\n"
source_yaml_url: https://artifacts.apis.io/markloop-io/authentication/markloop-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Agents
- Document Review
- Collaboration
- Comments
- HTML
- Artifacts
---
