---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Heptabase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Heptabase declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Heptabase
provider_slug: heptabase
scheme_count: 2
schemes:
- applies_to: https://api.heptabase.com/mcp
  authorization_endpoint: https://api.heptabase.com/auth
  bearer_methods:
  - header
  docs_quote: Any AI service that supports remote MCP servers can connect to Heptabase. In the service, find where to add an MCP server. Enter https://api.heptabase.com/mcp . Sign in to Heptabase when you are redirected, and authorize the connection.
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.heptabase.com
  name: heptabase-mcp-oauth
  pkce:
  - S256
  published_client_ids:
  - client: Grok (grok.com custom connector)
    client_id: e7567bc4-b98f-42f8-bb31-91088d112d2f
    quote: Heptabase provides this Client ID for Grok. It is not your email or account, and you do not need to apply for one.
  registration_endpoint: https://api.heptabase.com/v1/oauth/register
  scopes:
  - space:read
  - space:write
  token_endpoint: https://api.heptabase.com/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_jwt
  - client_secret_post
  - private_key_jwt
  - none
  type: oauth2
- applies_to: heptabase CLI
  description: The CLI runs on the user's computer and connects through the running Heptabase desktop app. It needs no API key and has no non-interactive token. It requires an active subscription ("Other accounts receive a 403 error even when the CLI is turned on").
  docs: https://support.heptabase.com/en/articles/14715462-heptabase-cli
  name: heptabase-cli-local
  type: local-session
slug: heptabase-authentication
source_filename: heptabase-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: https://api.heptabase.com/.well-known/openid-configuration\ndocs: https://support.heptabase.com/en/articles/12679581-heptabase-mcp\nname: Heptabase authentication\nnote: Heptabase publishes no REST API contract. Its developer surface is a remote MCP server, which uses OAuth 2.1, and a local CLI, which goes through the desktop app's signed-in session. The OAuth values below were read with GET from the discovery documents the MCP host publishes, (1) https://api.heptabase.com/.well-known/oauth-protected-resource (HTTP 200) and (2) /.well-known/openid-configuration (HTTP 200, reached by a 302 from /.well-known/oauth-authorization-server). The auth, token and registration endpoints were not called.\nschemes:\n- name: heptabase-mcp-oauth\n  type: oauth2\n  applies_to: https://api.heptabase.com/mcp\n  issuer: https://api.heptabase.com\n  authorization_endpoint: https://api.heptabase.com/auth\n  token_endpoint: https://api.heptabase.com/token\n\
  \  registration_endpoint: https://api.heptabase.com/v1/oauth/register\n  dynamic_client_registration: true\n  grant_types: [authorization_code, refresh_token]\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_jwt, client_secret_post, private_key_jwt, none]\n  bearer_methods: [header]\n  scopes: [space:read, space:write]\n  docs_quote: \"Any AI service that supports remote MCP servers can connect to Heptabase. In the service, find where to add an MCP server. Enter https://api.heptabase.com/mcp . Sign in to Heptabase when you are redirected, and authorize the connection.\"\n  published_client_ids:\n  - client: Grok (grok.com custom connector)\n    client_id: e7567bc4-b98f-42f8-bb31-91088d112d2f\n    quote: \"Heptabase provides this Client ID for Grok. It is not your email or account, and you do not need to apply for one.\"\n- name: heptabase-cli-local\n  type: local-session\n  applies_to: heptabase CLI\n  description: The CLI runs on the user's computer\
  \ and connects through the running Heptabase desktop app. It needs no API key and has no non-interactive token. It requires an active subscription (\"Other accounts receive a 403 error even when the CLI is turned on\").\n  docs: https://support.heptabase.com/en/articles/14715462-heptabase-cli\napi_keys: none documented\n"
source_yaml_url: https://artifacts.apis.io/heptabase/authentication/heptabase-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Knowledge Management
- Note Taking
- Whiteboards
- Productivity
- Artificial Intelligence
- MCP
- CLI
---
