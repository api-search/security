---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ChartCraft Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChartCraft declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ChartCraft
provider_slug: chartcraft-io
scheme_count: 2
schemes:
- authorization_url: https://chartcraft.io/oauth/authorize
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration_url: https://chartcraft.io/oauth/register
  revocation_url: https://chartcraft.io/oauth/revoke
  scopes:
  - forge
  token_endpoint_auth_methods:
  - none
  token_lifetime: an access token that lives one hour, renewed by a refresh token valid 30 days and rotated at every use
  token_url: https://chartcraft.io/oauth/token
  type: oauth2
- env_var: CHARTCRAFT_API_KEY
  header: 'Authorization: Bearer <key>'
  key_prefix: cc_live_
  limits: 'Up to 3 active keys, revoke any of them at any time. A key acts as you: same plan, same tokens.'
  name: apiKey
  scheme: bearer
  type: http
slug: chartcraft-io-authentication
source_filename: chartcraft-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://chartcraft.io/docs/mcp\n- https://chartcraft.io/.well-known/oauth-authorization-server\ndocs: https://chartcraft.io/docs/mcp\nsummary: The ChartCraft MCP server accepts OAuth 2.1 (authorization code + PKCE S256, dynamic client registration, client ID metadata documents) for hosted agents, or a static bearer API key created in Settings > API & agents for coding agents and CI.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://chartcraft.io/oauth/authorize\n  token_url: https://chartcraft.io/oauth/token\n  registration_url: https://chartcraft.io/oauth/register\n  revocation_url: https://chartcraft.io/oauth/revoke\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - forge\n  token_lifetime: an access token that lives one hour, renewed by a refresh token valid 30 days and rotated at every use\n- name: apiKey\n  type: http\n  scheme: bearer\n  header:\
  \ 'Authorization: Bearer <key>'\n  key_prefix: cc_live_\n  env_var: CHARTCRAFT_API_KEY\n  limits: 'Up to 3 active keys, revoke any of them at any time. A key acts as you: same plan, same tokens.'\n"
source_yaml_url: https://artifacts.apis.io/chartcraft-io/authentication/chartcraft-io-authentication.yml
summary_line: 2 schemes
tags:
- Business Intelligence
- Data Visualization
- Power BI
- Dashboards
- MCP
- Artificial Intelligence
- Reporting
---
