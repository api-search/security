---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Open Academy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Open Academy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Open Academy
provider_slug: openacademy-dev
scheme_count: 2
schemes:
- applies_to: https://app.openacademy.dev/api/mcp
  description: Public lessons without an account ("no sign-in", llms.txt).
  name: none
  type: none
- applies_to: https://app.openacademy.dev/api/mcp/study
  authorization_server_metadata: https://app.openacademy.dev/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://app.openacademy.dev/api/mcp/oauth/authorize
      refreshUrl: https://app.openacademy.dev/api/mcp/oauth/token
      scopes:
        study: Signed-in study access that keeps learner progress
      tokenUrl: https://app.openacademy.dev/api/mcp/oauth/token
  name: studyOAuth
  pkce: S256
  protected_resource_metadata: https://app.openacademy.dev/.well-known/oauth-protected-resource
  registration_endpoint: https://app.openacademy.dev/api/mcp/oauth/register
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: openacademy-dev-authentication
source_filename: openacademy-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.openacademy.dev/.well-known/oauth-protected-resource\ndocs: https://openacademy.dev/llms.txt\nsummary: Two MCP endpoints. The public endpoint https://app.openacademy.dev/api/mcp needs no sign-in. The study endpoint\n  https://app.openacademy.dev/api/mcp/study is an OAuth 2.0 protected resource (RFC 9728 metadata) with scope `study`, bearer\n  token in the Authorization header, authorization server https://app.openacademy.dev advertising authorization_code + refresh_token,\n  PKCE S256, public clients (token_endpoint_auth_methods_supported [none]) and dynamic client registration. The docs say\n  \"Approve the connection in your browser when your AI app asks you to sign in.\" Endpoints were read from discovery documents\n  only; the authorize/token/register endpoints were not called.\nschemes:\n- name: none\n  type: none\n  applies_to: https://app.openacademy.dev/api/mcp\n  description: Public lessons without an account\
  \ (\"no sign-in\", llms.txt).\n- name: studyOAuth\n  type: oauth2\n  applies_to: https://app.openacademy.dev/api/mcp/study\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.openacademy.dev/api/mcp/oauth/authorize\n      tokenUrl: https://app.openacademy.dev/api/mcp/oauth/token\n      refreshUrl: https://app.openacademy.dev/api/mcp/oauth/token\n      scopes:\n        study: Signed-in study access that keeps learner progress\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  registration_endpoint: https://app.openacademy.dev/api/mcp/oauth/register\n  bearer_methods: [header]\n  protected_resource_metadata: https://app.openacademy.dev/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://app.openacademy.dev/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/openacademy-dev/authentication/openacademy-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- Learning
- MCP
- AI Tutoring
- Spaced Repetition
- Open Source
---
