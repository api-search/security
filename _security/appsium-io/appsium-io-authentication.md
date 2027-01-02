---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Appsium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Appsium declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Appsium
provider_slug: appsium-io
scheme_count: 2
schemes:
- applies_to: https://app.appsium.io/mcp
  authorization_url: https://app.appsium.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: Appsium MCP OAuth
  note: AI assistants connect through OAuth with read-only access, short-lived tokens and rotating refresh tokens. Tokens expire after an hour and rotate.
  pkce: S256
  registration_url: https://app.appsium.io/api/oauth/public/register
  scopes:
  - appsium.read
  token_endpoint_auth_methods:
  - none
  token_url: https://app.appsium.io/api/oauth/public/token
  type: oauth2
- applies_to: Appsium CLI (appsium review)
  env_var: APPSIUM_TOKEN
  in: env
  key_prefix: aps_
  name: Appsium CLI token
  note: CLI tokens can only run pre-review scans and expire after 90 days; revocable from Settings.
  type: apiKey
slug: appsium-io-authentication
source_filename: appsium-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://appsium.io/features/mcp\n- https://appsium.io/security\n- https://app.appsium.io/.well-known/oauth-authorization-server\ndocs: https://appsium.io/security\nschemes:\n- name: Appsium MCP OAuth\n  type: oauth2\n  applies_to: https://app.appsium.io/mcp\n  flows: [authorization_code, refresh_token]\n  authorization_url: https://app.appsium.io/oauth/authorize\n  token_url: https://app.appsium.io/api/oauth/public/token\n  registration_url: https://app.appsium.io/api/oauth/public/register\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  scopes: [appsium.read]\n  note: \"AI assistants connect through OAuth with read-only access, short-lived tokens and rotating refresh tokens. Tokens expire after an hour and rotate.\"\n- name: Appsium CLI token\n  type: apiKey\n  in: env\n  env_var: APPSIUM_TOKEN\n  key_prefix: aps_\n  applies_to: Appsium CLI (appsium review)\n  note: CLI tokens can only run pre-review scans and expire\
  \ after 90 days; revocable from Settings.\n"
source_yaml_url: https://artifacts.apis.io/appsium-io/authentication/appsium-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- App Store Optimization
- Mobile App
- iOS
- MCP
- Analytics
- Marketing
---
