---
anonymous_access: false
api_key_in: []
api_specs:
- filename: notifar-io-openapi-generated.yml
  format: yaml
  label: Notifario REST API
  slug: notifar-io-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifar-io/openapi/_ae-authored/notifar-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Notifario Authentication
name_suffix: Authentication
oauth_flows: []
overview: Notifario declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Notifario
provider_slug: notifar-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  evidence: https://notifar.io/docs/api
  format: nfk_ API key
  header: Authorization
  name: bearer
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  authorization_url: https://notifar.io/oauth/authorize
  evidence: https://notifar.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_url: https://notifar.io/oauth/register
  revocation_url: https://notifar.io/oauth/revoke
  scopes:
  - read
  - write
  token_url: https://notifar.io/oauth/token
  type: oauth2
slug: notifar-io-authentication
source_filename: notifar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://notifar.io/docs/api\n- https://notifar.io/docs/mcp\n- https://notifar.io/.well-known/oauth-authorization-server\ndocs: https://notifar.io/docs/api\nsummary: 'REST API uses an account API key created in the dashboard (Settings -> API keys) sent as Authorization: Bearer nfk_...; keys can be read-only or write. The MCP server accepts the same key or OAuth 2.1 (authorization code + PKCE S256, dynamic client registration, public clients).'\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  format: nfk_ API key\n  header: Authorization\n  applies_to:\n  - REST API\n  - MCP server\n  evidence: https://notifar.io/docs/api\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://notifar.io/oauth/authorize\n  token_url: https://notifar.io/oauth/token\n  registration_url: https://notifar.io/oauth/register\n  revocation_url: https://notifar.io/oauth/revoke\n\
  \  pkce: S256\n  scopes:\n  - read\n  - write\n  applies_to:\n  - MCP server\n  evidence: https://notifar.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/notifar-io/authentication/notifar-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Monitoring
- Uptime Monitoring
- Website Monitoring
- Server Monitoring
- SSL Monitoring
- Incidents
- Status Pages
- MCP
- Russia
---
