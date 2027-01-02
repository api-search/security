---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sytex-openapi-generated.yml
  format: yaml
  label: Sytex REST API
  slug: sytex-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sytex/openapi/_ae-authored/sytex-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sytex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sytex declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sytex
provider_slug: sytex
scheme_count: 3
schemes:
- applies_to: Sytex REST API (app.sytex.io/api)
  description: Tokens are created in Settings > Roles and approvals > API tokens; each has a Client ID and a Client secret shown once to the named recipient (retrievable within 7 days). The token acts as an API service user (or an existing staff member) with that user's roles. Secrets can be rotated; API access is enabled by Sytex on request.
  format: Token <CLIENT_SECRET>
  header: Authorization
  in: header
  name: apiToken
  type: apiKey
- applies_to: Sytex MCP Server
  description: MCP clients discover the authorization server from the protected-resource metadata and sign in with the person's own Sytex user, picking one organization per connection.
  dynamic_client_registration: true
  flow: authorizationCode
  issuer: https://mcp.sytex.io
  name: mcpOAuth
  pkce: S256
  type: oauth2
- applies_to: interactive sign-in to the Sytex app and CLI login
  docs: https://help.sytex.io/en/articles/17760328-sytex-sso-login-configuration
  name: sso
  protocols:
  - SAML 2.0
  - OpenID Connect
  type: sso
slug: sytex-authentication
source_filename: sytex-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://help.sytex.io/en/articles/17760449-api-token-activation-and-use\n- https://help.sytex.io/en/articles/17760348-run-via-api-with-files\n- https://mcp.sytex.io/.well-known/oauth-authorization-server\ndocs: https://help.sytex.io/en/articles/17760449-api-token-activation-and-use\nschemes:\n- name: apiToken\n  type: apiKey\n  in: header\n  header: Authorization\n  format: Token <CLIENT_SECRET>\n  applies_to: Sytex REST API (app.sytex.io/api)\n  description: Tokens are created in Settings > Roles and approvals > API tokens; each has a Client ID and a Client secret shown once to the named recipient (retrievable within 7 days). The token acts as an API service user (or an existing staff member) with that user's roles. Secrets can be rotated; API access is enabled by Sytex on request.\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  issuer: https://mcp.sytex.io\n\
  \  applies_to: Sytex MCP Server\n  description: MCP clients discover the authorization server from the protected-resource metadata and sign in with the person's own Sytex user, picking one organization per connection.\n- name: sso\n  type: sso\n  protocols:\n  - SAML 2.0\n  - OpenID Connect\n  applies_to: interactive sign-in to the Sytex app and CLI login\n  docs: https://help.sytex.io/en/articles/17760328-sytex-sso-login-configuration\nsummary:\n  api: 'Authorization: Token header'\n  mcp: OAuth 2.x authorization code + PKCE with dynamic client registration\n"
source_yaml_url: https://artifacts.apis.io/sytex/authentication/sytex-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Field Operations
- Field Service Management
- Telecommunications
- Infrastructure
- Workflow Automation
- Work Orders
- MCP
- CLI
---
