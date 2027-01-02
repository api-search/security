---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hanoo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hanoo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Hanoo
provider_slug: hanoo-io
scheme_count: 2
schemes:
- evidence: https://mcp.hanoo.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.hanoo.io/oauth/authorize
      refreshUrl: https://mcp.hanoo.io/oauth/token
      scopes:
      - server.read
      - application.read
      - deployment.read
      - job.read
      - application.create
      - database.create
      - deployment.create
      - deployment.rollback
      - application.update
      tokenUrl: https://mcp.hanoo.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  lifetime: 'OAuth access: 1 hour; connection: up to 90 days.'
  name: oauth2
  pkce: S256
  registration_endpoint: https://mcp.hanoo.io/oauth/register
  revocation_endpoint: https://mcp.hanoo.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- env_var: HANOO_API_TOKEN
  evidence: https://hanoo.io/docs/mcp
  header: Authorization
  lifetime: 'API tokens: 7, 30 or 90 days.'
  name: api-token
  notes: Created in the dashboard under API tokens; shown once, stored only as a fingerprint; needs the api_token.manage permission; 25 active per person per organization.
  scheme: bearer
  type: http
slug: hanoo-io-authentication
source_filename: hanoo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://hanoo.io/docs/mcp\n- https://mcp.hanoo.io/.well-known/oauth-protected-resource/mcp\n- https://mcp.hanoo.io/.well-known/oauth-authorization-server\ndocs: https://hanoo.io/docs/mcp\nsummary: 'The MCP server accepts OAuth 2.1 (authorization code with PKCE S256, dynamic client registration and client ID metadata documents) for hosted clients, or a scoped, expiring API token sent as Authorization: Bearer for manual clients. Requests from a web page are refused (403 origin_not_allowed).'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.hanoo.io/oauth/authorize\n      tokenUrl: https://mcp.hanoo.io/oauth/token\n      refreshUrl: https://mcp.hanoo.io/oauth/token\n      scopes:\n      - server.read\n      - application.read\n      - deployment.read\n      - job.read\n      - application.create\n      - database.create\n      - deployment.create\n      - deployment.rollback\n\
  \      - application.update\n  registration_endpoint: https://mcp.hanoo.io/oauth/register\n  revocation_endpoint: https://mcp.hanoo.io/oauth/revoke\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  lifetime: 'OAuth access: 1 hour; connection: up to 90 days.'\n  evidence: https://mcp.hanoo.io/.well-known/oauth-authorization-server\n- name: api-token\n  type: http\n  scheme: bearer\n  header: Authorization\n  env_var: HANOO_API_TOKEN\n  lifetime: 'API tokens: 7, 30 or 90 days.'\n  notes: Created in the dashboard under API tokens; shown once, stored only as a fingerprint; needs the api_token.manage permission; 25 active per person per organization.\n  evidence: https://hanoo.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/hanoo-io/authentication/hanoo-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Hosting
- Self-Hosting
- Server Management
- Deployment
- MCP
- AI Agents
- Platform-as-a-Service
- DevOps
---
