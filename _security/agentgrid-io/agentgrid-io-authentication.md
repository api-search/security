---
anonymous_access: true
api_key_in: []
api_specs:
- filename: agentgrid-io-openapi-generated.yml
  format: yaml
  label: AgentGrid Agent HTTP API
  slug: agentgrid-agent-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgrid-io/openapi/_ae-authored/agentgrid-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AgentGrid.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentGrid.io declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AgentGrid.io
provider_slug: agentgrid-io
scheme_count: 3
schemes:
- authorization_endpoint: https://api.agentgrid.io/oauth/authorize
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  - urn:animaapp:params:oauth:grant-type:handoff_token
  issuer: https://api.agentgrid.io
  metadata: https://api.agentgrid.io/.well-known/oauth-authorization-server
  name: oauth2
  registration_endpoint: https://api.agentgrid.io/oauth/register
  revocation_endpoint: https://api.agentgrid.io/oauth/revoke
  scopes:
  - mcp:tools
  token_endpoint: https://api.agentgrid.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: Access token returned by /oauth/token (token_type Bearer, expires_in 604800 in the documented example).
  name: bearer
  scheme: bearer
  type: http
- description: POST /v1/generationSessions accepts unauthenticated requests and returns an artifactUrl plus a one-time handoffToken; anonymous artifacts are read-only and expire after 24 hours unless claimed.
  name: anonymous
  type: none
slug: agentgrid-io-authentication
source_filename: agentgrid-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AgentGrid.io authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://api.agentgrid.io/connect\ndocs: https://agentgrid.io/docs/governance/token-lifetimes\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  - urn:animaapp:params:oauth:grant-type:handoff_token\n  issuer: https://api.agentgrid.io\n  authorization_endpoint: https://api.agentgrid.io/oauth/authorize\n  token_endpoint: https://api.agentgrid.io/oauth/token\n  registration_endpoint: https://api.agentgrid.io/oauth/register\n  revocation_endpoint: https://api.agentgrid.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - mcp:tools\n  metadata: https://api.agentgrid.io/.well-known/oauth-authorization-server\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Access token returned by /oauth/token (token_type Bearer, expires_in 604800 in the documented example).\n- name: anonymous\n  type: none\n  description:\
  \ POST /v1/generationSessions accepts unauthenticated requests and returns an artifactUrl plus a one-time handoffToken; anonymous artifacts are read-only and expire after 24 hours unless claimed.\ntoken_lifetimes:\n  access_token: 7 days, renewed by the CLI or MCP client\n  refresh: refresh tokens rotate and work only once\n  approval_limit: 90 days for login, 30 for an invite or claimed handoff\n  inactivity: 30 days without running anything retires the credential\n  device_code: about 15 minutes\n  git_token: at most one hour\ndocs_related:\n- https://agentgrid.io/docs/connect-your-agent/how-agents-connect\n"
source_yaml_url: https://artifacts.apis.io/agentgrid-io/authentication/agentgrid-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- MCP
- Collaboration
- Workspace
- Artifacts
- Publishing
- Developer Tools
---
