---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simplyprint-io-openapi-generated.yml
  format: yaml
  label: SimplyPrint API
  slug: simplyprint-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplyprint-io/openapi/_ae-authored/simplyprint-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SimplyPrint Authentication
name_suffix: Authentication
oauth_flows: []
overview: SimplyPrint declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SimplyPrint
provider_slug: simplyprint-io
scheme_count: 3
schemes:
- description: 'Auth is one header: X-API-KEY: your_key_here. Keys are created under account settings -> API (https://simplyprint.io/panel/user_settings/api); each key is bound to your user and inherits your permissions in the account.'
  header: X-API-KEY
  in: header
  name: apiKey
  plan_requirement: Pro and above unlocks API access; Free and Basic plans do not expose an API.
  recommended_for: your own integrations against your own account
  type: apiKey
- authorization_url: https://simplyprint.io/panel/oauth2/authorize
  client_provisioning: Approved OAuth2 clients are provisioned by SimplyPrint via the OAuth2 Client Request Form (https://forms.gle/rC9AzWwNtwMmWXE68).
  flow: authorizationCode
  name: oauth2
  recommended_for: third-party apps that other SimplyPrint customers connect to their own account
  scopes_ref: scopes/simplyprint-io-scopes.yml
  token_url: https://simplyprint.io/api/0/oauth2/Token
  token_usage: 'Authorization: Bearer ACCESS_TOKEN on /api/{companyId}/{endpoint}; call /account/GetUser after exchange to learn which company the user picked'
  type: oauth2
- description: The SimplyPrint MCP server is OAuth2-based, scope-gated, Pro and above (https://simplyprint.io/features/mcp).
  name: mcp-oauth2
  type: oauth2
slug: simplyprint-io-authentication
source_filename: simplyprint-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://simplyprint.io/features/api.md\ndocs: https://apidocs.simplyprint.io/\nname: SimplyPrint authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-KEY\n  description: \"Auth is one header: X-API-KEY: your_key_here. Keys are created under account settings -> API (https://simplyprint.io/panel/user_settings/api); each key is bound to your user and inherits your permissions in the account.\"\n  recommended_for: your own integrations against your own account\n  plan_requirement: \"Pro and above unlocks API access; Free and Basic plans do not expose an API.\"\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://simplyprint.io/panel/oauth2/authorize\n  token_url: https://simplyprint.io/api/0/oauth2/Token\n  token_usage: \"Authorization: Bearer ACCESS_TOKEN on /api/{companyId}/{endpoint}; call /account/GetUser after exchange to learn which company the user picked\"\
  \n  scopes_ref: scopes/simplyprint-io-scopes.yml\n  client_provisioning: \"Approved OAuth2 clients are provisioned by SimplyPrint via the OAuth2 Client Request Form (https://forms.gle/rC9AzWwNtwMmWXE68).\"\n  recommended_for: third-party apps that other SimplyPrint customers connect to their own account\n- name: mcp-oauth2\n  type: oauth2\n  description: \"The SimplyPrint MCP server is OAuth2-based, scope-gated, Pro and above (https://simplyprint.io/features/mcp).\"\nnotes:\n- \"Base URL https://api.simplyprint.io/{companyId}/{endpoint}; {companyId} is the account ID, not a version.\"\n- \"The pipeline OpenAPI (openapi/_ae-authored) declares only the X-API-KEY scheme; OAuth2 is documented, not declared in a published contract.\"\n- \"Docs not exercised: auth/token endpoints were read, never called.\"\n"
source_yaml_url: https://artifacts.apis.io/simplyprint-io/authentication/simplyprint-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- 3D Printing
- Printer Management
- Fleet Management
- Manufacturing
- Cloud
- Webhook
- MCP
---
