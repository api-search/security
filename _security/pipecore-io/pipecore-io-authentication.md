---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Pipecore Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipecore declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pipecore
provider_slug: pipecore-io
scheme_count: 1
schemes:
- authorization_url: https://api.pipecore.io/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: pipecoreOAuth
  pkce:
  - S256
  registration_url: https://api.pipecore.io/oauth/register
  revocation_url: https://api.pipecore.io/oauth/revoke
  scopes:
  - projects:read
  - projects:write
  - apps:read
  - apps:write
  - git:read
  - git:write
  - logs:read
  - env:read
  - env:create
  - env:write
  - integrations:read
  - integrations:write
  - db:read
  - db:write
  - ssh:exec
  token_endpoint_auth_methods:
  - none
  token_url: https://api.pipecore.io/oauth/token
  type: oauth2
slug: pipecore-io-authentication
source_filename: pipecore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.pipecore.io/.well-known/oauth-authorization-server\nsummary: OAuth 2.0 authorization code flow with PKCE (S256) and dynamic client registration, for MCP clients connecting to https://api.pipecore.io/mcp; bearer token in the Authorization header.\nschemes:\n- name: pipecoreOAuth\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://api.pipecore.io/oauth/authorize\n  token_url: https://api.pipecore.io/oauth/token\n  registration_url: https://api.pipecore.io/oauth/register\n  revocation_url: https://api.pipecore.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - projects:read\n  - projects:write\n  - apps:read\n  - apps:write\n  - git:read\n  - git:write\n  - logs:read\n  - env:read\n  - env:create\n  - env:write\n  - integrations:read\n  - integrations:write\n  - db:read\n\
  \  - db:write\n  - ssh:exec\ndocs: https://pipecore.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/pipecore-io/authentication/pipecore-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Platform-as-a-Service
- Deployment
- Hosting
- MCP
- AI Agents
- Database
- DevOps
- Russia
---
