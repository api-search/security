---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AppDeploy Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: AppDeploy Cloud declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AppDeploy Cloud
provider_slug: appdeploy-dev
scheme_count: 3
schemes:
- authorization_url: https://appdeploy.dev/oauth/authorize
  bearer_methods:
  - header
  metadata: https://appdeploy.dev/.well-known/oauth-authorization-server
  name: oauth2
  scopes:
  - mcp:read
  - mcp:write
  - mcp:radar
  token_url: https://appdeploy.dev/oauth/token
  type: oauth2
- description: Scoped workspace API key for non-interactive CI runners.
  env_var: APPDEPLOY_API_KEY
  key_prefix: ad_live_
  name: apiKey
  scheme: bearer
  type: http
- description: 'appdeploy login: 1-click browser device verification; credentials saved to ~/.config/appdeploy/credentials.json (0600).'
  name: deviceLogin
  type: device-verification
slug: appdeploy-dev-authentication
source_filename: appdeploy-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://appdeploy.dev/.well-known/oauth-protected-resource\n- https://appdeploy.dev/.well-known/oauth-authorization-server\n- https://www.npmjs.com/package/@appdeploy/cli\n- https://github.com/davimaciel1/appdeploy\nsummary: The remote MCP server is an OAuth 2.1 protected resource (authorization server https://appdeploy.dev);\n  the CLI and stdio MCP package authenticate with a browser device login or a scoped workspace API key (ad_live_\n  prefix) in APPDEPLOY_API_KEY.\nschemes:\n- name: oauth2\n  type: oauth2\n  authorization_url: https://appdeploy.dev/oauth/authorize\n  token_url: https://appdeploy.dev/oauth/token\n  metadata: https://appdeploy.dev/.well-known/oauth-authorization-server\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp:radar\n  bearer_methods:\n  - header\n- name: apiKey\n  type: http\n  scheme: bearer\n  key_prefix: ad_live_\n  env_var: APPDEPLOY_API_KEY\n  description: Scoped workspace API key for non-interactive\
  \ CI runners.\n- name: deviceLogin\n  type: device-verification\n  description: 'appdeploy login: 1-click browser device verification; credentials saved to ~/.config/appdeploy/credentials.json\n    (0600).'\ndocs: https://www.npmjs.com/package/@appdeploy/cli\n"
source_yaml_url: https://artifacts.apis.io/appdeploy-dev/authentication/appdeploy-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Mobile
- Continuous Delivery
- Over-the-Air Updates
- Expo
- React Native
- MCP
- App Store
---
