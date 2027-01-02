---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Borg Authentication
name_suffix: Authentication
oauth_flows: []
overview: Borg declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Borg
provider_slug: borghq-io
scheme_count: 2
schemes:
- authorization_endpoint: https://odin.borghq.io/oauth/authorize
  evidence: https://odin.borghq.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  name: oauth2
  pkce: S256
  registration_endpoint: https://odin.borghq.io/api/oauth/register
  scopes:
  - read
  - write
  - openid
  - email
  token_endpoint: https://odin.borghq.io/api/oauth/token
  type: oauth2
- access_levels:
  - Read only
  - Read and write
  description: API key created in Settings > API and agents, sent as a Bearer token to the MCP address or via ODIN_API_KEY for the npm package.
  evidence: https://docs.borghq.io/team/api-keys.md
  expiry_options:
  - In 90 days
  - In a year
  - Never
  name: api-key
  scheme: bearer
  type: http
slug: borghq-io-authentication
source_filename: borghq-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.borghq.io/team/api-keys.md\n- https://docs.borghq.io/agent/mcp.md\n- https://odin.borghq.io/.well-known/oauth-authorization-server\ndocs: https://docs.borghq.io/team/api-keys.md\nsummary: Agents connect to the Odin MCP server by OAuth 2.0 sign-in (authorization code + PKCE, dynamic client registration) or with a user API key sent as a Bearer token. Keys are Read only or Read and write, expire in 90 days, a year or never, act with the creator's role, and require step-up verification to create.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_endpoint: https://odin.borghq.io/oauth/authorize\n  token_endpoint: https://odin.borghq.io/api/oauth/token\n  registration_endpoint: https://odin.borghq.io/api/oauth/register\n  scopes:\n  - read\n  - write\n  - openid\n  - email\n  evidence: https://odin.borghq.io/.well-known/oauth-authorization-server\n- name: api-key\n\
  \  type: http\n  scheme: bearer\n  description: API key created in Settings > API and agents, sent as a Bearer token to the MCP address or via ODIN_API_KEY for the npm package.\n  access_levels:\n  - Read only\n  - Read and write\n  expiry_options:\n  - In 90 days\n  - In a year\n  - Never\n  evidence: https://docs.borghq.io/team/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/borghq-io/authentication/borghq-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Penetration Testing
- Code Review
- Attack Surface Management
- Vulnerability Management
- MCP
- AI Agents
- DevSecOps
---
