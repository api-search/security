---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CometWeb Authentication
name_suffix: Authentication
oauth_flows: []
overview: CometWeb declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CometWeb
provider_slug: cometweb-io
scheme_count: 2
schemes:
- applies_to: https://app.cometweb.io/api/mcp
  authorization_url: https://app.cometweb.io/api/oauth/authorize
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce: S256
  registration_endpoint: https://app.cometweb.io/api/oauth/register
  revocation_endpoint: https://app.cometweb.io/api/oauth/revoke
  scopes:
  - projects.read
  - tasks.write
  - indexnow.write
  - scans.write
  - analytics.read
  - pen.read
  - pen.write
  source: https://app.cometweb.io/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  token_url: https://app.cometweb.io/api/oauth/token
  type: oauth2
- applies_to: agent API and the CometLens extension
  description: 'Integrations page: "A key you create in the app, under Settings" (paid plans, from Growth). The agent API itself has no public reference.'
  name: api-key
  source: https://cometweb.io/integrations
  type: apiKey
slug: cometweb-io-authentication
source_filename: cometweb-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.cometweb.io/.well-known/oauth-authorization-server\n- https://cometweb.io/integrations\n- https://cometweb.io/insight/mcp\ndocs: https://cometweb.io/integrations\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://app.cometweb.io/api/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - none\n  authorization_url: https://app.cometweb.io/api/oauth/authorize\n  token_url: https://app.cometweb.io/api/oauth/token\n  registration_endpoint: https://app.cometweb.io/api/oauth/register\n  revocation_endpoint: https://app.cometweb.io/api/oauth/revoke\n  bearer_methods:\n  - header\n  scopes:\n  - projects.read\n  - tasks.write\n  - indexnow.write\n  - scans.write\n  - analytics.read\n  - pen.read\n  - pen.write\n  source: https://app.cometweb.io/.well-known/oauth-authorization-server\n- name: api-key\n  type: apiKey\n\
  \  applies_to: agent API and the CometLens extension\n  description: 'Integrations page: \"A key you create in the app, under Settings\" (paid plans, from Growth). The agent API itself has no public reference.'\n  source: https://cometweb.io/integrations\n"
source_yaml_url: https://artifacts.apis.io/cometweb-io/authentication/cometweb-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Website Audit
- SEO
- Accessibility
- Performance
- MCP
- AI Agents
- Open Source
---
