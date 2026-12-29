---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Quizard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quizard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Quizard
provider_slug: quizard-io
scheme_count: 1
schemes:
- applies_to: https://app.quizard.io/mcp/quizard
  dynamic_client_registration: https://app.quizard.io/oauth/register
  evidence:
  - observed: '{"resource":"https://app.quizard.io","authorization_servers":["https://app.quizard.io"],"scopes_supported":["mcp:use"]}'
    status: 200
    url: https://app.quizard.io/.well-known/oauth-protected-resource
  - status: 200
    url: https://app.quizard.io/.well-known/oauth-authorization-server
  - quote: You sign in once, choose what the assistant may do, and can disconnect any app from settings.
    url: https://quizard.io/integrations
  flows:
    authorizationCode:
      authorizationUrl: https://app.quizard.io/oauth/authorize
      refresh: true
      tokenUrl: https://app.quizard.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: quizard_oauth
  pkce: S256
  protected_resource_metadata: https://app.quizard.io/.well-known/oauth-protected-resource
  scopes:
  - mcp:use
  type: oauth2
slug: quizard-io-authentication
source_filename: quizard-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Quizard authentication\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://app.quizard.io/.well-known/oauth-authorization-server\ndocs: https://quizard.io/integrations\nnote: Quizard publishes no REST API or OpenAPI. The only programmatic surface is the remote MCP server (https://app.quizard.io/mcp/quizard, streamable HTTP, per the MCP registry entry io.quizard/quizard). Its OAuth metadata was read from the published well-known discovery documents (GET only); no authorization, token or registration endpoint was called.\nschemes:\n- name: quizard_oauth\n  type: oauth2\n  applies_to: https://app.quizard.io/mcp/quizard\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.quizard.io/oauth/authorize\n      tokenUrl: https://app.quizard.io/oauth/token\n      refresh: true\n  pkce: S256\n  dynamic_client_registration: https://app.quizard.io/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  scopes: ['mcp:use']\n  protected_resource_metadata:\
  \ https://app.quizard.io/.well-known/oauth-protected-resource\n  evidence:\n  - url: https://app.quizard.io/.well-known/oauth-protected-resource\n    status: 200\n    observed: '{\"resource\":\"https://app.quizard.io\",\"authorization_servers\":[\"https://app.quizard.io\"],\"scopes_supported\":[\"mcp:use\"]}'\n  - url: https://app.quizard.io/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://quizard.io/integrations\n    quote: You sign in once, choose what the assistant may do, and can disconnect any app from settings.\n"
source_yaml_url: https://artifacts.apis.io/quizard-io/authentication/quizard-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Education
- EdTech
- Flashcards
- Study Tools
- Artificial Intelligence
- MCP
---
