---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simplifyd-systems-ai-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud Computer Control API
  slug: ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-ai-openapi-generated.yml
- filename: simplifyd-systems-api-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud HTTP API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-api-openapi-generated.yml
- filename: simplifyd-systems-ui-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud Static Sites and Buckets API
  slug: ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-ui-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Simplifyd Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simplifyd Systems declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Simplifyd Systems
provider_slug: simplifyd-systems
scheme_count: 3
schemes:
- description: A project API token sent as a bearer token. Scoped to a project, and optionally to a single environment. Created with edge token create or in Project Settings → Tokens.
  docs: https://docs.cloud.simplifyd.com/docs/api#authentication
  name: projectToken
  prefix: sk_proj_
  scheme: bearer
  type: http
- description: A workspace token for work that belongs to the workspace, such as buying domains or managing DNS. Created by a workspace owner under Settings → Tokens → Workspace Tokens; works only on the routes its scopes allow.
  docs: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens
  name: workspaceToken
  prefix: sk_ws_
  scheme: bearer
  type: http
- description: Used by the hosted MCP server at https://mcp.simplifyd.com/mcp; the user signs in and picks which workspaces to share.
  dynamic_registration: https://api.cloud.simplifyd.com/v1/oauth/register
  evidence: https://api.cloud.simplifyd.com/.well-known/oauth-authorization-server (HTTP 200, 2026-12-23)
  flows:
    authorizationCode:
      authorizationUrl: https://api.cloud.simplifyd.com/v1/oauth/authorize
      refreshUrl: https://api.cloud.simplifyd.com/v1/oauth/token
      scopes:
        identity: ''
        offline_access: ''
        workspace: ''
      tokenUrl: https://api.cloud.simplifyd.com/v1/oauth/token
  name: oauth2
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: simplifyd-systems-authentication
source_filename: simplifyd-systems-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.cloud.simplifyd.com/docs/api#authentication\ndocs: https://docs.cloud.simplifyd.com/docs/api#authentication\nname: Simplifyd Cloud authentication\nschemes:\n- name: projectToken\n  type: http\n  scheme: bearer\n  prefix: sk_proj_\n  description: A project API token sent as a bearer token. Scoped to a project, and optionally to a single environment. Created\n    with edge token create or in Project Settings → Tokens.\n  docs: https://docs.cloud.simplifyd.com/docs/api#authentication\n- name: workspaceToken\n  type: http\n  scheme: bearer\n  prefix: sk_ws_\n  description: A workspace token for work that belongs to the workspace, such as buying domains or managing DNS. Created by\n    a workspace owner under Settings → Tokens → Workspace Tokens; works only on the routes its scopes allow.\n  docs: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n\
  \      authorizationUrl: https://api.cloud.simplifyd.com/v1/oauth/authorize\n      tokenUrl: https://api.cloud.simplifyd.com/v1/oauth/token\n      refreshUrl: https://api.cloud.simplifyd.com/v1/oauth/token\n      scopes:\n        identity: ''\n        workspace: ''\n        offline_access: ''\n  pkce: S256\n  dynamic_registration: https://api.cloud.simplifyd.com/v1/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  description: Used by the hosted MCP server at https://mcp.simplifyd.com/mcp; the user signs in and picks which workspaces\n    to share.\n  evidence: https://api.cloud.simplifyd.com/.well-known/oauth-authorization-server (HTTP 200, 2026-12-23)\nsecurity_notes:\n- 'Keep the token on your server: call the API from a backend, serverless function or worker, never from browser code.'\n- API tokens are stored hashed and shown once.\n- Two-factor authentication (TOTP) is available on every account.\n"
source_yaml_url: https://artifacts.apis.io/simplifyd-systems/authentication/simplifyd-systems-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cloud Hosting
- Containers
- Database
- Object Storage
- Zero Rating
- Nigeria
- Africa
- Developer Platform
- MCP
---
