---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Attunement Authentication
name_suffix: Authentication
oauth_flows: []
overview: Attunement declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Attunement
provider_slug: attunement
scheme_count: 1
schemes:
- applies_to: https://app.attunementclinical.com/api/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://app.attunementclinical.com/api/auth/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.attunementclinical.com/api/auth/mcp/authorize
      refreshUrl: https://app.attunementclinical.com/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://app.attunementclinical.com/api/auth/mcp/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.attunementclinical.com
  name: mcp-oauth2
  pkce:
    code_challenge_methods:
    - S256
  response_modes:
  - query
  response_types:
  - code
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: attunement-authentication
source_filename: attunement-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://app.attunementclinical.com/.well-known/oauth-authorization-server\nevidence:\n- url: https://app.attunementclinical.com/.well-known/oauth-protected-resource\n  status: 200\n- url: https://app.attunementclinical.com/.well-known/oauth-authorization-server\n  status: 200\nnote: No OpenAPI or auth docs page is published. The profile is read from the provider's own RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata for its MCP server; anonymous calls to the MCP endpoint return 401 (pre-flight). Token, authorize and registration endpoints were NOT called.\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: https://app.attunementclinical.com/api/mcp\n  bearer_methods: [header]\n  issuer: https://app.attunementclinical.com\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.attunementclinical.com/api/auth/mcp/authorize\n      tokenUrl: https://app.attunementclinical.com/api/auth/mcp/token\n\
  \      refreshUrl: https://app.attunementclinical.com/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: {code_challenge_methods: [S256]}\n  dynamic_client_registration: https://app.attunementclinical.com/api/auth/mcp/register\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n  response_modes: [query]\n"
source_yaml_url: https://artifacts.apis.io/attunement/authentication/attunement-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Medical Records
- Behavioral Health
- Clinical Documentation
- Artificial Intelligence
- Medical-Legal
---
