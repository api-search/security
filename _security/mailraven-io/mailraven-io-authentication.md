---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mailraven Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mailraven declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mailraven
provider_slug: mailraven-io
scheme_count: 1
schemes:
- applies_to: https://app.mailraven.io/mcp
  authorization_endpoint: https://app.mailraven.io/oauth/authorize
  authorization_server: https://app.mailraven.io/
  bearer_methods:
  - header
  dynamic_client_registration: true
  evidence:
  - https://app.mailraven.io/.well-known/oauth-protected-resource/mcp (HTTP 200, RFC 9728 metadata, bearer_methods_supported [header])
  - https://app.mailraven.io/.well-known/oauth-authorization-server (HTTP 200, RFC 8414 metadata)
  flows:
  - authorization_code
  - refresh_token
  - client_credentials
  id_token_signing_alg:
  - RS256
  introspection_endpoint: https://app.mailraven.io/oauth/introspect
  name: oauth2
  note: 'grant_types_supported in the authorization-server metadata includes client_credentials, but the docs describe only the interactive per-user Allow flow for agents. Revocation, as the docs describe it: disconnect the agent on the Agent page in Mailraven ("Its access stops right away").'
  openid_connect: true
  pkce:
  - S256
  - plain
  registration_endpoint: https://app.mailraven.io/oauth/register
  revocation_endpoint: https://app.mailraven.io/oauth/revoke
  token_endpoint: https://app.mailraven.io/oauth/token
  type: oauth2
slug: mailraven-io-authentication
source_filename: mailraven-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mailraven.io/docs/mcp-server\ndocs: https://mailraven.io/docs/mcp-server\nsummary: >-\n  Mailraven exposes no REST API and issues no API keys. The only programmatic surface is the\n  remote MCP server at https://app.mailraven.io/mcp, protected by OAuth 2.0. Docs: \"Your agent\n  registers itself with Mailraven. No API key or client ID to copy.\" The user logs in, sees which\n  agent connects to which organisation and what it may do, and clicks Allow; the agent then gets a\n  token \"for you and that organisation\". The unauthenticated MCP endpoint answers 401 (pre-flight\n  probe). Discovery documents were read with GET only; no token, registration or authorize call was made.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.mailraven.io/mcp\n  flows: [authorization_code, refresh_token, client_credentials]\n  pkce: [S256, plain]\n  dynamic_client_registration: true\n  authorization_server: https://app.mailraven.io/\n\
  \  authorization_endpoint: https://app.mailraven.io/oauth/authorize\n  token_endpoint: https://app.mailraven.io/oauth/token\n  registration_endpoint: https://app.mailraven.io/oauth/register\n  revocation_endpoint: https://app.mailraven.io/oauth/revoke\n  introspection_endpoint: https://app.mailraven.io/oauth/introspect\n  bearer_methods: [header]\n  openid_connect: true\n  id_token_signing_alg: [RS256]\n  evidence:\n  - https://app.mailraven.io/.well-known/oauth-protected-resource/mcp (HTTP 200, RFC 9728 metadata, bearer_methods_supported [header])\n  - https://app.mailraven.io/.well-known/oauth-authorization-server (HTTP 200, RFC 8414 metadata)\n  note: >-\n    grant_types_supported in the authorization-server metadata includes client_credentials, but the\n    docs describe only the interactive per-user Allow flow for agents. Revocation, as the docs describe\n    it: disconnect the agent on the Agent page in Mailraven (\"Its access stops right away\").\n"
source_yaml_url: https://artifacts.apis.io/mailraven-io/authentication/mailraven-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email Marketing
- Newsletters
- Email Campaigns
- MCP
- AI Agents
- European Union
---
