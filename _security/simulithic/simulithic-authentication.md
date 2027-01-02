---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Simulithic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simulithic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Simulithic
provider_slug: simulithic
scheme_count: 2
schemes:
- applies_to: https://app.simulithic.com/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://app.simulithic.com/oauth/authorize
      refresh: true
      tokenUrl: https://app.simulithic.com/oauth/token
  name: oauth2-mcp
  pkce: S256
  registration_endpoint: https://app.simulithic.com/oauth/register
  scopes:
  - simulithic
  source: https://app.simulithic.com/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: Simulithic CLI and CI
  env_var: SIMULITHIC_TOKEN
  lifetime: CI tokens minted with `simulithic token --name github-ci` last 90 days; logout revokes the machine token server-side
  name: cli-api-token
  note: Docs describe the token and its env var; the HTTP header it travels in is not documented.
  scheme: bearer
  source: https://www.simulithic.com/docs/cli
  type: http
slug: simulithic-authentication
source_filename: simulithic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://app.simulithic.com/.well-known/oauth-authorization-server\ndocs: https://www.simulithic.com/docs/cli\nsummary: The MCP server uses OAuth 2.0 authorization code with PKCE and dynamic client registration (browser sign-in, no token to paste). The CLI saves a per-machine API token after signup/login; CI uses\n  a separately minted SIMULITHIC_TOKEN that lasts 90 days.\nschemes:\n- name: oauth2-mcp\n  type: oauth2\n  applies_to: https://app.simulithic.com/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.simulithic.com/oauth/authorize\n      tokenUrl: https://app.simulithic.com/oauth/token\n      refresh: true\n  registration_endpoint: https://app.simulithic.com/oauth/register\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - simulithic\n  bearer_methods:\n  - header\n  source: https://app.simulithic.com/.well-known/oauth-authorization-server\n- name: cli-api-token\n  type: http\n\
  \  scheme: bearer\n  applies_to: Simulithic CLI and CI\n  env_var: SIMULITHIC_TOKEN\n  lifetime: CI tokens minted with `simulithic token --name github-ci` last 90 days; logout revokes the machine token server-side\n  note: Docs describe the token and its env var; the HTTP header it travels in is not documented.\n  source: https://www.simulithic.com/docs/cli\n"
source_yaml_url: https://artifacts.apis.io/simulithic/authentication/simulithic-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Testing
- End-to-End Testing
- AI Agents
- Quality Assurance
- Monitoring
- MCP
- Developer Tools
---
