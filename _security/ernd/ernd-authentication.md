---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: ernd Authentication
name_suffix: Authentication
oauth_flows: []
overview: ernd declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ernd
provider_slug: ernd
scheme_count: 1
schemes:
- applies_to: https://app.ernd.ai/mcp
  authorization_response_iss_parameter_supported: true
  bearer_methods_supported:
  - header
  dynamic_client_registration: https://app.ernd.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.ernd.ai/oauth/authorize
      refreshUrl: https://app.ernd.ai/oauth/token
      scopes:
        ernd.actions: published in scopes_supported; no description is published
        ernd.read: published in scopes_supported; no description is published
      tokenUrl: https://app.ernd.ai/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://app.ernd.ai
  name: ernd-oauth2
  pkce:
    code_challenge_methods_supported:
    - S256
  protected_resource_metadata: https://app.ernd.ai/.well-known/oauth-protected-resource
  revocation_endpoint: https://app.ernd.ai/oauth/revoke
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: ernd-authentication
source_filename: ernd-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://app.ernd.ai/.well-known/oauth-authorization-server\ndocs: null\nsummary: >-\n  ernd publishes no API reference or authentication docs. Its only machine surface, the \"ernd AI Spend\"\n  MCP server at https://app.ernd.ai/mcp, is protected by OAuth 2.0 as described by its own RFC 9728\n  protected-resource metadata and RFC 8414 authorization-server metadata (both fetched with GET,\n  HTTP 200). Anonymous requests to the MCP endpoint return 401 with a Bearer resource_metadata\n  challenge. No OAuth endpoint was called; values below are copied from the metadata documents.\nschemes:\n- name: ernd-oauth2\n  type: oauth2\n  applies_to: https://app.ernd.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.ernd.ai/oauth/authorize\n      tokenUrl: https://app.ernd.ai/oauth/token\n      refreshUrl: https://app.ernd.ai/oauth/token\n      scopes:\n        ernd.read: published in scopes_supported; no description\
  \ is published\n        ernd.actions: published in scopes_supported; no description is published\n  pkce:\n    code_challenge_methods_supported: [S256]\n  dynamic_client_registration: https://app.ernd.ai/oauth/register\n  revocation_endpoint: https://app.ernd.ai/oauth/revoke\n  token_endpoint_auth_methods_supported: [none]\n  grant_types_supported: [authorization_code, refresh_token]\n  bearer_methods_supported: [header]\n  authorization_response_iss_parameter_supported: true\n  protected_resource_metadata: https://app.ernd.ai/.well-known/oauth-protected-resource\n  issuer: https://app.ernd.ai\n"
source_yaml_url: https://artifacts.apis.io/ernd/authentication/ernd-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Credit Cards
- Corporate Cards
- Rewards
- Artificial Intelligence
- Payments
---
