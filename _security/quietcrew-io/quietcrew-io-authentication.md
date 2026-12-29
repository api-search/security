---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: QuietCrew Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuietCrew declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: QuietCrew
provider_slug: quietcrew-io
scheme_count: 1
schemes:
- authorization_response_iss_parameter_supported: true
  authorization_url: https://app.quietcrew.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  docs_quote: QuietCrew signs you in with OAuth, so there is no key or token to copy.
  flows:
  - authorization_code
  - refresh_token
  name: quietcrew-oauth
  pkce: S256
  registration_url: https://app.quietcrew.io/oauth/register
  resource: https://app.quietcrew.io/mcp
  resource_metadata: https://app.quietcrew.io/.well-known/oauth-protected-resource
  revocation_url: https://app.quietcrew.io/oauth/revoke
  scopes:
  - quietcrew
  token_endpoint_auth_methods:
  - none
  token_url: https://app.quietcrew.io/oauth/token
  type: oauth2
slug: quietcrew-io-authentication
source_filename: quietcrew-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.quietcrew.io/.well-known/oauth-authorization-server\ndocs: https://quietcrew.io/connect-claude/\nname: QuietCrew authentication\nnote: QuietCrew publishes no OpenAPI. The only programmatic surface is the remote MCP server at https://app.quietcrew.io/mcp (401 unauthenticated in pre-flight). The scheme below was read from the server's published OAuth discovery documents (RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata), both fetched with GET (200). No token, register or authorize endpoint was called.\nschemes:\n- name: quietcrew-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://app.quietcrew.io/oauth/authorize\n  token_url: https://app.quietcrew.io/oauth/token\n  registration_url: https://app.quietcrew.io/oauth/register\n  revocation_url: https://app.quietcrew.io/oauth/revoke\n  token_endpoint_auth_methods: [none]\n\
  \  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported: true\n  scopes: [quietcrew]\n  bearer_methods: [header]\n  resource: https://app.quietcrew.io/mcp\n  resource_metadata: https://app.quietcrew.io/.well-known/oauth-protected-resource\n  docs_quote: \"QuietCrew signs you in with OAuth, so there is no key or token to copy.\"\napi_keys: none documented\nevidence:\n- url: https://app.quietcrew.io/.well-known/oauth-protected-resource\n  status: 200\n- url: https://app.quietcrew.io/.well-known/oauth-authorization-server\n  status: 200\n- url: https://quietcrew.io/connect-claude/\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/quietcrew-io/authentication/quietcrew-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- AI Employees
- Automation
- Small Business
- Model Context Protocol
- SEO
---
