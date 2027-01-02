---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: postule.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: postule.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: postule.io
provider_slug: postule-io
scheme_count: 1
schemes:
- authorization_endpoint: https://postule.io/api/a/connect
  bearer_methods:
  - header
  flows:
  - authorization_code
  - refresh_token
  issuer: https://postule.io
  name: mcp-oauth
  note: Read from the published authorization-server metadata; the endpoints themselves were not called. Public tools (job search, salaries, company guides) need no account.
  pkce: S256
  registration_endpoint: https://postule.io/api/mcp/oauth/register
  revocation_endpoint: https://postule.io/api/mcp/oauth/revoke
  scopes:
  - mcp:read
  - mcp:write
  surface: https://postule.io/mcp
  token_endpoint: https://postule.io/api/mcp/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: postule-io-authentication
source_filename: postule-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://postule.io/.well-known/oauth-authorization-server; https://postule.io/.well-known/oauth-protected-resource; https://postule.io/connecteur-ia\ndocs: https://postule.io/connecteur-ia\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  surface: https://postule.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  issuer: https://postule.io\n  authorization_endpoint: https://postule.io/api/a/connect\n  token_endpoint: https://postule.io/api/mcp/oauth/token\n  registration_endpoint: https://postule.io/api/mcp/oauth/register\n  revocation_endpoint: https://postule.io/api/mcp/oauth/revoke\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - mcp:read\n  - mcp:write\n  note: Read from the published authorization-server metadata; the endpoints themselves were not called. Public tools (job search, salaries, company\n    guides) need no account.\n"
source_yaml_url: https://artifacts.apis.io/postule-io/authentication/postule-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Job
- Recruiting
- Job Search
- Careers
- Salaries
- MCP
- France
---
